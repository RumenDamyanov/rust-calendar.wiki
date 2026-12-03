## Development

```bash
make quality
make coverage
make audit
```

`make quality` checks `rustfmt`, runs Clippy with warnings denied, and runs the tests. Coverage uses `cargo-tarpaulin`.

CI runs on `master` and on pull requests to `master`. A GitHub Release publishes the crate. The tag is `v0.1.0-beta.1` or `0.1.0-beta.1`, and it must match `Cargo.toml`. If that workflow does not start for a pre-release, run **Publish to crates.io** from the Actions tab on branch `master` and enter the tag.

Check these pages with:

```bash
wiki/scripts/update-wiki.sh
```

`wiki/` is gitignored.
