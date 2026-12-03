## Examples

### A reminder

```rust
use rumenx_calendar::Alarm;

event.alarm = Some(Alarm {
    trigger: "-PT15M".into(),
    description: "Reminder".into(),
});
```

`-PT15M` is 15 minutes before the start. `P1DT2H` and `20260301T140000Z` are also accepted. `PT` and `15M` are rejected.

The alarm is a display alarm. The calendar text contains `BEGIN:VALARM`, `ACTION:DISPLAY`, and `END:VALARM`.

### Recurrence

```rust
event.rrule = Some("FREQ=MONTHLY;INTERVAL=2".into());
```

The value must start with `FREQ=` and one of `SECONDLY`, `MINUTELY`, `HOURLY`, `DAILY`, `WEEKLY`, `MONTHLY`, or `YEARLY`. Extra parts look like `KEY=VALUE`. A trailing semicolon is rejected.

### An organizer that is not an email

```rust
event.organizer = Some("Hall A".into());
```

A value that contains `@` and does not already start with `mailto:` is written as `mailto:` plus that value. A value without `@` is written as itself. The common name is the text you passed.
