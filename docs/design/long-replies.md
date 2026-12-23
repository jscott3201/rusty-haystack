# Long history and watch replies

Status: proposed on 2026-12-23. Read against `4b532e1`. Nothing here is built yet.

A grid `hisRead` is built whole and counted against one budget, so there is always a length the
server cannot return. A watch has the same limit in another place: its whole view must fit in one
message. This note says how both work without that limit.

It is about the grid routes. The scoped and the typed calls are at the end.

## The largest reply of each kind

| Reply | Largest |
| --- | --- |
| Grid `hisRead` of one point | Every sample the point holds, up to 1,000,000 |
| The same over HTTP/1.0 | 16 MiB |
| Grid `hisRead` of several points | 100 points, with the same time limits as one point |
| Scoped and typed `hisRead` | 10,000 samples and 16 MiB, or less if the application selects less |
| Watch answer over HTTP | 1,000 points and 4 MiB |
| Watch message over WebSocket | 1,000 points and 1 MiB |

Measured in a release build: a number sample takes 37 bytes in Zinc, 59 in JSON v3 and 122 in JSON
v4. A million samples are 37 to 122 MB, and take 1.2 to 3.5 seconds to encode. A thousand points
with 18 tags take 207 KB in Zinc, 409 KB in JSON v3 and 623 KB in JSON v4.

## History

### The reply leaves in pieces

A piece is 1,024 samples or 256 KiB of text, whichever comes first. The server reads a piece,
encodes it, hands it to the connection, and reads the next one only when the connection asks. One
long read holds one piece of samples, its text and what the connection buffers, less than 1 MiB
together.

**The first piece is read before the status is sent.** An unknown point, a bad range, a missing
permission and a store that fails at once keep the status they have today. A history that fits in
the first piece leaves as one body with its length, with the same bytes as today.

JSON goes out in pieces too. `rows` is the last member of the grid in both JSON formats, so the
server writes the grid without rows up to that bracket, then the rows, then the end. The text is the
same as today's.

### When a read fails after the first rows

**The server breaks the reply off, and never ends it properly.** In code, the body yields an error.
Over HTTP/1.1 the last chunk is then missing, and a client that follows the protocol reports an
incomplete body. A trial with axum 0.8.9 showed this: `curl` ended with exit code 18, and Python's
`urllib` raised `IncompleteRead`.

- Only a read that reached the end of its range ends properly. Every other end breaks the reply off,
  and the server logs the point and the reason.
- Zinc gets no marker of its own at the end. Clients would not know it, and it would change every
  reply.
- **HTTP/1.0 has no chunks.** In the same trial `curl` took a broken reply for a complete one. For
  an HTTP/1.0 request the server therefore builds the reply whole, up to 16 MiB, and refuses a longer
  one with 422. Some proxies speak HTTP/1.0 to the server behind them. `docs/server-api.md` says so.

### One reply shows one state of the store

Today a write to the point during a read ends that read, and so does any change to any entity,
because the read compares the revision of the whole graph. On a live server a long read would seldom
finish.

**A grid read returns what the store held when the read began.** The memory, SQLite and PostgreSQL
stores all answer reads from the same structure in memory, one sorted list per point. That list
becomes a list of shared pieces of up to 2,048 samples. A read keeps pointers to the pieces of its
range, about 1,000 for a million samples, and copies none. A write replaces the pieces it touches,
and a reader keeps the old ones until it ends. Samples that arrive or are evicted during the read do
not change the reply.

`HistoryProvider` gets a second way to open a read, for a fixed state. Its default opens a live read
as today. A provider that does not offer a fixed state is still safe: if the point's history changes,
the read is broken off.

The same change makes writes cheaper. Today each write through `HistoryMutationService` copies and
charges every sample the point already holds, and the SQLite and PostgreSQL stores then delete and
insert all of its rows. In a trial with default limits, a point with 2,570 samples took one more, and
a point with 2,600 refused it. That is less than two days at one sample per minute, and the durable
stores have no other way to write. A write must copy, charge and store only what it changes. That is
RH-130.

### Access during a reply

Before each piece the server checks that the user may still read histories, this point and the tags
it needs, and that the point still has the same `kind`, `unit` and `tz`. If not, the reply is broken
off. The same happens when the session ends or the application stops. Other changes to the graph no
longer matter.

### What limits a request

| Limit | Value | At the limit |
| --- | --- | --- |
| Whole reply | 10 minutes | Broken off |
| Time a client may take to accept the next piece | 30 seconds | Broken off |
| Reading one piece from the store | 5 seconds, today's limit for a request | Broken off |
| History reads at once | 8 in all, 2 for one user, as today | 429 before the reply starts |

- There is no limit of its own for rows.
- Without sign-in all callers are one user, so only the limit of 8 applies to them.
- After the first piece a long read gives back its place among the ordinary reads. Otherwise eight
  slow readers would block every other request.
- The task that owns the read keeps the time, not the body. The connection does not ask a body for
  data while the client reads nothing, so a timer there would never run.
- These numbers are a new type, `LongReadLimits`, that an application can change. `HistoryLimits`
  keeps governing the scoped and the typed reads.

### Several points in one request

The batch form (RH-102) opens a fixed read for each point before the first piece, then joins them by
timestamp. Each point shows one state. The points do not share one, because the stores have no state
across points. The request counts as one read.

## Watches

### What the server keeps

Today a watch keeps a full copy of what it last sent and reserves space for it by a factor of
twelve. With the raised limits of 0.10.2 that is about 14 MiB for each watch.

**A grid watch keeps only the ids, in the order of the request, and a 16-byte digest of the last row
it sent for each.** That is about 200 bytes for a point, or 200 KB for a watch of 1,000. All watches
together keep the limit of 128 MiB. Grid watches no longer go through the scoped delivery, which has
a 1 MiB limit and an acknowledgement that the grid calls do not have.

### Opening and polling

- **`watchSub`** answers with one row for each id, in the order of the request. If the answer is over
  the size limit, nothing is subscribed, and the error names the limit. The client then opens the
  watch with fewer ids and adds the rest in a second call.
- **`watchPoll`** builds the current rows and sends those whose digest changed. If nothing in the
  graph changed since the last answer, it builds none.
- **A poll never fails because of its size.** It stops at the limit. The rows left out keep their old
  digest, so the next poll sends them.
- With `refresh` (RH-100) the server forgets the digests and answers as above.
- All rows of one answer come from one state of the graph, as today.
- 1,001 ids are refused with an error that names the limit. The limit for the size of a request must
  let 1,000 ids through. Today 64 KiB stops them.
- A change in what the user may see ends the watch, as today.

A watch answer is built whole and has a length. At 4 MiB it needs no pieces.

### WebSocket

A message stays at 1 MiB, because released clients refuse a larger one. That is 1,000 points of about
1 KB each. For a larger view, `watchSub` over WebSocket accepts the `watchId` of an open watch, which
it refuses today, so a client can open it in steps.

Today the server pushes every row of every watch twice a second whenever anything in the graph
changed. A push will carry only the rows that changed since the last push, with the same rule at the
limit. A poll does not depend on what was pushed, so the watch keeps a second digest for each point.
This changes what a push contains, and `CHANGELOG.md` says so.

## What is charged

Today a sample counts as 512 bytes and more, times 32 for work and times 64 for memory. In memory it
is 112 bytes and its text.

- **A sample** is charged 112 bytes and the length of its text for memory, and the same plus the
  bytes written for work.
- **An entity** is charged its encoded size for memory, and that plus the bytes written for work.
- A long read has a new budget for each piece. A piece gives its memory back when it leaves.

`bounded-history-v1` replies keep their reported limits. They reach them more often, because the count
is nearer to the real cost.

## The scoped and the typed calls

Both keep one bounded reply. The scoped one states how it ended and how many rows it has before its
first row, and the typed one checks its whole result against the function's type.

They share the reading: the pieces, the checks before each piece and the charges are the same code.
The typed call without the `history` marker also reads a fixed state. A request with the marker keeps
the live read, because `bounded-history-v1` promises to report a changed generation. Scoped and typed
watches do not change.

## What was not checked

- How Haxall and other clients report a reply that is broken off. The Haxall check gets a case for it.
- HTTP/2, which `haystack serve` does not offer. A broken reply is a reset stream there.
- The time to poll 1,000 points, and the memory of eight long reads. Both build issues measure them.

## Order of the work

1. RH-129: keep a point's history in shared pieces, with reads of a fixed state.
2. RH-130: make a write copy, charge and store only what it changes. It needs step 1.
3. RH-116, the reply in pieces, which needs step 1. RH-102 follows it.
4. RH-117, the watch of 1,000 points. It needs none of these, and comes before RH-100, which changes
   the same code.
