# Priority levels in the grid pointWrite

Status: proposed on 2026-12-23. Read against `4b532e1`. Nothing here is built yet.

In Haystack 4 a writable point has 17 levels. A write or a release concerns one level, and the first
level with a value wins, counted from 1. Our grid route keeps no levels. It sets `curVal` and
`writeLevel` on the entity, so a write at level 17 replaces an operator's at level 8, and a release
does nothing.

This note is about the grid route, which a request without `Xeto-Version: 5` reaches. The typed
`ph.api::pointWrite` keeps its behaviour. For the operation itself, see
[Ops](https://project-haystack.org/doc/docHaystack/Ops) and
[Points](https://project-haystack.org/doc/docHaystack/Points) in the Haystack documentation.

## Where the levels are kept

**The server keeps the levels in memory, in a store of its own. The rules for one point are shared
with the typed service.** The part of `SimulatedCommandService` that holds 17 slots, finds the
winner, checks a value against the point and ends a timed write becomes a type of its own in
`haystack-app`. Both use it.

Using the whole service does not fit. It needs a signed-in session, which `haystack serve` without
sign-in does not have. It never changes the entity, which is what other clients read. It stops
accepting commands for a point whose `kind` or `unit` has changed since. And it holds 128 points by
default.

If an application selects the typed service, the grid route answers 501 and names the typed one. A
point must never have two sets of levels.

## What a request means

| `level` | `val` | Meaning |
| --- | --- | --- |
| Missing or null | Missing or null | Read the 17 levels |
| 1 to 17 | Missing or null | Release that level |
| 1 to 17 | A value | Write that level |
| Missing or null | A value | Refused. Today it writes level 17. |
| Anything else | Any | Refused. Today a fraction is cut off. |

- **A read** has exactly one row and needs only the permission to read. The other two need the
  permission to write. So the route asks for the first, and its handler checks for the second.
- **A write** may have several rows, as today, each a write or a release. All rows are checked before
  the first one counts, and all are applied together. A row without a valid `id`, and a request with
  no row, are refused. Today the first is skipped without a word.
- **The value** has to fit the `kind` of the point: Bool, Number or Str. A Number without a unit
  takes the unit of the point, and another unit is refused. A point without a `kind` takes any of
  the three. A Str has at most 4,096 bytes.
- **`who`** is the text of the request, or else the name of the signed-in user, or else empty. It has
  at most 256 bytes. It is information and proves nothing, so the log names the signed-in user as
  well.
- **`duration`** is allowed for a write at level 8 only: a positive Number with a unit of time, up to
  365 days. A new write at the level replaces the old end, and a release removes it.

Level 17 starts with the `writeDef` of the entity, if there is one. A write at 17 replaces it until
the server stops.

## What changes on the entity

These tags are set after a write, a release or the end of a timed write, in the same step as the
levels. A watch therefore sees one change. When the winner stays the same, the entity does not
change.

| Tag | Value |
| --- | --- |
| `writeVal` | The winning value. Removed when no level has one. |
| `writeLevel` | The winning level, and 17 when no level has a value |
| `writeStatus` | `unbound`, which the Haystack definitions give to a point that is bound to no output. `writeErr` is removed. A status that a host has set stays, see below. |
| `curVal` | **No longer changed**, except as follows |

`curVal` is what a point measures. A server without equipment that writes it claims that the command
took effect. For a simulation that wants this, a point may carry the marker `curTracksWrite`, which
Haxall uses too. Then `curVal` follows `writeVal`, and is removed with it. The writable points of
`haystack serve --demo` carry the marker, so the demo looks as before.

**This is the change that callers notice.** A caller who writes a point and reads `curVal` back has to
read `writeVal`, or add the marker to the entity. It goes in the migration notes of 0.11.0.

An entity file may bring `writeVal` and `writeLevel` from another system. They stay as loaded until
the first write or release of that point, and are not taken as a level: nobody knows who set them,
or until when.

## haystack serve

- With no setting, every entity with the marker `writable` accepts writes, as today. There is no new
  flag.
- With sign-in switched off, anyone who reaches the server may write, as today. `who` is then what
  the request says.
- With PostgreSQL as the store, the route answers 501, as today. That holds for a read as well.

**Nothing survives a restart.** The server keeps no file of its own for entities either. After a
start, each point has only its `writeDef`. A client sees that the levels are empty and that
`serverBootTime` in `about` is new. We add nothing to the answer of a write, because Haystack 4 asks
for an empty grid. `docs/server-api.md` says all this in the first lines about the operation.

## Time, order and size

- The end of a timed write is measured with a clock that does not jump. One task, owned by the
  application, waits for the next end. Each request also ends what is due first, so an embedding
  without that task still gives right answers.
- One lock covers all levels, and the graph is locked inside it, never the other way round. Two
  writers at two levels both keep their value.
- The store holds only points that were written, so the number of writable entities bounds it. When
  an entity is gone, its levels go with it at the next request for it or the next end of a timed
  write.
- When the `kind` or `unit` of a point changes, its levels no longer mean the same. The next request
  for it clears them first, and the log says so.

## A host with equipment

A host that embeds the server follows `writeVal` and `writeLevel` in the graph, sends the value to the
equipment, and sets `writeStatus`, `writeErr` and `curVal` from what the equipment answers. The server
sets `writeStatus` only when the point has none or has `unbound`, so it does not write over the host's.
The empty answer of a write means that the level holds the value, and never that equipment moved.
The levels are gone after a restart, so such a host reads its equipment first and does not take an
empty level for a release.

Equipment with a priority array of its own, such as a BACnet device, needs more: our levels and the
device's could disagree. Such a host must not offer this route for those points, and leaves out
`writable` on them. A trait that lets a host answer for the whole array is possible later. We add it
when a host asks for it.

## Order of the work

1. RH-128 makes the levels of one point a type that both services use.
2. RH-104 adds the store, writes, releases, timed writes and the tags on the entity.
3. RH-111 adds the read.

## How it was checked

The behaviour of today comes from a live run against `bda6630` on 2026-12-23 and from the code. The
rules of Haystack 4 come from the two pages above and from the definitions in
`haystack-core/data/defs.trio`. Nothing was built or run for this note.
