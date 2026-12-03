## Serving the file

`to_ics` returns a `String`. The content type is `text/calendar`.

### Write a file

```rust
std::fs::write("workshop.ics", calendar.to_ics())?;
```

### Axum

Axum is not a dependency of this crate. An application on Axum 0.7 or 0.8 can return the calendar:

```rust
use axum::routing::get;
use axum::Router;
use rumenx_calendar::CALENDAR_MIME;

async fn calendar() -> impl axum::response::IntoResponse {
    let body = sample().to_ics();
    (
        [(
            "content-disposition",
            "attachment; filename=\"workshop.ics\"",
        )],
        ([( "content-type", CALENDAR_MIME )], body),
    )
}

fn app() -> Router {
    Router::new().route("/workshop.ics", get(calendar))
}
```

A simpler pair is enough when you only need the type:

```rust
([( "content-type", rumenx_calendar::CALENDAR_MIME )], calendar.to_ics())
```

A Laravel Rust route is on [Laravel Rust](Laravel-Rust).
