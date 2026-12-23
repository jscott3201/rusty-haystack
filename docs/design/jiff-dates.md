# Dates and times on jiff

Status: proposed on 2026-12-23. Read against `92d8048`, and tried with jiff 1.1.1. Nothing here is
built yet.

`chrono` and `chrono-tz` are unmaintained, and three public types expose chrono. From 0.11.0 the
public types are those of [jiff](https://docs.rs/jiff), used directly. jiff 1.0 came out on
2026-11-15 with a promise to stay on 1.x, which is what makes it fit for a public type. It
renamed `Zoned` to `ZonedDateTime`, so older examples do not compile.

The text on the wire stays the same, apart from the three cases under "What is refused".

## The types

| Today | From 0.11.0 |
| --- | --- |
| `Kind::Date(chrono::NaiveDate)` | `Kind::Date(jiff::civil::Date)` |
| `Kind::Time(chrono::NaiveTime)` | `Kind::Time(jiff::civil::Time)` |
| `HDateTime { dt: DateTime<FixedOffset>, tz_name }` | `HDateTime { timestamp, offset, tz_name }`, below |
| `HisItem::ts: DateTime<FixedOffset>`, and the bounds of a stored history | `jiff::Timestamp` |

```rust
pub struct HDateTime {
    /// The instant.
    pub timestamp: jiff::Timestamp,
    /// The offset from UTC that was written beside it.
    pub offset: jiff::tz::Offset,
    /// The Haystack zone name, as written. It may be one that nobody knows.
    pub tz_name: String,
}

impl HDateTime {
    /// The date and time on a clock in that place.
    pub fn local(&self) -> jiff::civil::DateTime;
    /// With the rules of the named zone, for calendar arithmetic. `None` if the zone is not
    /// known. Needs the feature `time-zones`.
    pub fn to_zoned_datetime(&self) -> Option<jiff::ZonedDateTime>;
}
```

**Why not `ZonedDateTime` in the field.** It looks like the natural match, but:

- It carries a zone of its own beside `tz_name`, and the two could disagree. A zone name that we
  do not know has no `ZonedDateTime` at all, and such a value must still be read and written back.
- It is 40 bytes and not `Copy`. `Timestamp` and `Offset` are 20 bytes together and both `Copy`,
  like the chrono type they replace. A store keeps up to 1,000,000 samples of one point.

Two values are equal when the instant and the zone name are equal, and they are ordered by the
instant. The offset does not count. That is today's rule.

A history sample needs only the instant. A read works out the offset from the point's zone, and
never uses the stored one. Stores keep their text form. New samples are written with `+00:00`,
and old ones with any offset are still read. Release 0.10 can read both.

`haystack_core` exports the crate again as `haystack_core::jiff`, so that an application can name
the version that we use.

## What is refused

jiff covers less than chrono in a few places. Every case below ends in an error that names the
value and the reason, and never in a changed value.

| Input | chrono today | jiff | Our answer |
| --- | --- | --- | --- |
| Second 60, such as `23:59:60` | Kept as a leap second | Silently read as second 59 | **Refused.** Two samples could otherwise fall on one instant. |
| An instant after `9999-12-30T22:00:00.999999999Z` | Accepted | Error | **Refused.** Fantom, which Haxall runs on, ends at 2099. |
| `2024-1-1`, `+2024-01-01` or `8:5:3` in JSON | Accepted | Error | **Refused**, as Zinc does today. |
| Year 0000 to 9999 in a date | Accepted | Accepted | Accepted |
| An offset of 24 hours or more | Error | Accepted below 26 hours | Refused, as today |
| More than nine digits of a second | Cut to nine | Error | Cut to nine, as today |
| `2024-01-01T00:00Z`, `T08:12:05`, `20240101`, an offset without a colon | Error | Accepted | Refused where it is refused today |

So **a codec checks the text against its own grammar first and calls jiff second.** It never hands
over text and trusts the parser to be as strict as chrono.

A leap second can also stand in a store, in a typed value or in a sample. The last one was at the
end of 2016, and the time zone database says since its version 2026f that there will be no more.
Opening such a store gives an error that names the point and the sample. We do not move a
stored sample to another instant without a word.

**Before 1970 jiff counts the other way.** Half a second before the epoch is second 0 and
nanosecond -500,000,000 in jiff, and second -1 and nanosecond 500,000,000 in chrono. Our stores
and typed values keep the second form. The code that writes and reads them works from
`as_nanosecond()` with `div_euclid` and `rem_euclid`, never from `subsec_nanosecond()`.

## Time zone rules

`tz_for` and the map from city to IANA name stay. Behind them:

```rust
pub fn offset_at(name: &str, instant: Timestamp) -> Option<Offset>;
pub fn resolve_local_offset(name: &str, local: civil::DateTime) -> Option<AmbiguousOffset>;
```

`jiff::tz::AmbiguousOffset` takes the place of chrono's `LocalResult`: `Unambiguous`, `Gap` for a
skipped hour and `Fold` for a repeated one. A caller that refuses a skipped or repeated midnight
today refuses the same two cases after.

**The rules come from the copy that jiff bundles** (`TimeZoneDatabase::bundled()`), as they come
from inside `chrono-tz` today. The data file is 207 KB. The system's own database is not
used unless the application asks for it:

- Our checks compare offsets exactly. Two machines with different rules would refuse each other's
  samples.
- jiff looks in one database only. On the Linux system used for this note, the system's copy lacks
  57 of the 538 zones that Haystack names, such as `Canada/Pacific`. The Alpine image that we build has
  no copy, and Windows has none.

The price is that rules get old with our release. That has already happened: `chrono-tz` stopped at
version 2025b, and on 2026-12-23 it gives a wrong offset for 12 zones, Vancouver and Winnipeg among
them. RH-125 repairs that in 0.10.2. For the time after:

- An application may choose another database once, before the first use:
  `set_time_zone_database(TimeZoneDatabase) -> Result<(), AlreadySet>`. A name that is not in it
  is looked up in the bundled one.
- A scheduled check fails when a newer version of the bundled data is out. A new version of the
  data alone is reason enough for a patch release. Cuba's last change reached the
  database five days before it took effect.

## Features and what stays

- `haystack-core` depends on `jiff` with `default-features = false` and `std`.
- The feature `time-zones` replaces `chrono-tz`. It adds `tzdb-bundle-always`, and is off by default
  in `haystack-core`, as `chrono-tz` is. The client, the application and the analytics crate turn
  it on, as they do today.
- **Arrow.** Our columns are built from whole numbers, so no chrono value crosses into Arrow.
  `arrow-array` still depends on chrono itself, so the crate stays in the tree of the analytics
  package, and so does the ignore for its advisory.
- **Python.** Users keep getting `datetime` objects. Our code builds them from single fields already
  and does not use PyO3's conversions, so it does not matter that PyO3 0.30.1 supports jiff 0.2 only.
- `env_logger` brings jiff 0.2 into the tools. It appears in no public type.

## Migration

| 0.10 | 0.11 |
| --- | --- |
| `NaiveDate::from_ymd_opt(2024, 1, 15)` | `civil::Date::new(2024, 1, 15)` |
| `NaiveTime::from_hms_opt(8, 12, 5)` | `civil::Time::new(8, 12, 5, 0)` |
| `HDateTime::new(dt, "New_York")` | `HDateTime::new(timestamp, offset, "New_York")` |
| `hdt.dt.timestamp()` | `hdt.timestamp.as_second()` |
| `hdt.dt.offset().local_minus_utc()` | `hdt.offset.seconds()` |
| `hdt.dt.naive_local()` | `hdt.local()` |
| `hdt.dt.year()` | `hdt.local().year()` |
| `Utc::now().fixed_offset()` | `Timestamp::now()`, with `Offset::UTC` |
| `LocalResult::Single(offset)` | `AmbiguousOffset::Unambiguous { offset }` |
| `LocalResult::None`, `Ambiguous(a, b)` | `Gap { before, after }`, `Fold { before, after }` |
| Feature `chrono-tz` | Feature `time-zones` |

An application that stays on chrono for its own code converts through whole nanoseconds,
`timestamp.as_nanosecond()`. We offer no conversion of ours, because it would keep chrono in the
public API. In Python only the refused values above change: they raise
`ValueError`.

## Order of the work

1. RH-43 fixes today's text and bytes with tests. The three newly refused cases go in a list of
   their own, and only those tests change later.
2. RH-61 moves the other crates onto helpers in core.
3. RH-90 switches the types, and RH-81 removes chrono and adds the check for new rules.

## How it was checked

A small program ran chrono 0.4.46 and jiff 1.1.1 over the inputs in the second table, printed the
sizes and the limits, and compared the offset of all 538 zones every five days from 1900 to 2200.
Apart from the changes of 2026, the two differ in corrections to the past for Tijuana and
its aliases, Dublin and Tehran, in one hour at each clock change for Chisinau and Tiraspol since
2025, and in 175 zones after 2099, where the data of `chrono-tz` ends and jiff goes on with the
rule.
