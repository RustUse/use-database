# Releasing use-database

`use-database` uses a staged first-publish flow. Publish independent focused crates first, then dependent focused crates, and publish the facade crate last after crates.io propagation.

## Local readiness

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo test --workspace --no-default-features
cargo doc --workspace --all-features --no-deps
```

## Publish order

1. Focused crates that do not depend on other focused crates.
2. Focused crates that depend on `use-db-name` or another local primitive crate.
3. `use-database` facade crate.

Do not add automatic publishing beyond the existing manual release-plz workflows without reviewing the first-publish order.
