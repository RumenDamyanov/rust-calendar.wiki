## Quick start

```rust
use chrono::{Duration, TimeZone, Utc};
use rumenx_calendar::{Calendar, Event};

let start = Utc.with_ymd_and_hms(2026, 3, 1, 15, 0, 0).unwrap();
let mut calendar = Calendar::new();
calendar
    .set_name("Workshop")
    .unwrap()
    .add(Event {
        uid: "launch@example.com".into(),
        summary: "Launch".into(),
        start,
        end: start + Duration::hours(1),
        dtstamp: None,
        location: Some("Hall A".into()),
        description: Some("Bring a notebook.".into()),
        url: Some("https://example.com/launch".into()),
        rrule: Some("FREQ=WEEKLY".into()),
        organizer: Some("ada@example.com".into()),
        attendees: vec!["room@example.com".into()],
        alarm: None,
    })
    .unwrap();

let body = calendar.to_ics();
```

`body` uses CRLF. The media type is `CALENDAR_MIME` (`text/calendar`). `DTSTAMP` matches `DTSTART` because `dtstamp` is `None`.

An end before the start is rejected and the calendar is unchanged.
