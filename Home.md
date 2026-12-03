## rumenx-calendar

`rumenx-calendar` builds iCalendar documents. It checks each event when you add it. It does not send mail or serve HTTP.

This is beta `0.1.0-beta.1`.

Repository: [RumenDamyanov/rust-calendar](https://github.com/RumenDamyanov/rust-calendar)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Examples](Examples)
- [Serving the file](Serving)
- [Laravel Rust](Laravel-Rust)
- [Development](Development)

### How this crate differs

- You choose the UID. [php-calendar](https://github.com/RumenDamyanov/php-calendar) generates a new id on every render.
- When `dtstamp` is unset, the renderer uses the event start. php-calendar uses the current time.
- Start and end are UTC timestamps in the form `YYYYMMDDTHHMMSSZ`.
- There is no framework adapter.

The other Rust crates are [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap), [rust-feed](https://github.com/RumenDamyanov/rust-feed), [rust-vcard](https://github.com/RumenDamyanov/rust-vcard), and [rust-seo](https://github.com/RumenDamyanov/rust-seo). Each has its own API.
