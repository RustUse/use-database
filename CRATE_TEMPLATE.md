# RustUse Database Crate Template

Use this checklist when adding a focused crate to the `use-database` workspace.

## Checklist

- Keep package metadata inherited from the workspace wherever possible.
- Prefer no dependencies for primitive database vocabulary crates.
- Use README-driven crate docs with `#![doc = include_str!("../README.md")]`.
- Use explicit error enums for fallible constructors.
- Add unit tests for accepted and rejected values.
- Keep drivers, clients, ORM behavior, migrations, full parsers, full formatters, query builders, and query execution out of scope.

## Validation

```sh
cargo fmt --all -- --check
cargo check --workspace --all-features
cargo check --workspace --all-features --examples
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo test --workspace --no-default-features
cargo doc --workspace --all-features --no-deps
```
