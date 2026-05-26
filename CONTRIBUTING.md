# Contributing to RustUse/use-database

Thank you for helping improve `use-database`.

This workspace keeps database utilities small, primitive, dependency-light, and framework-free. Contributions should avoid database connections, network calls, query execution, ORM behavior, migration execution, full SQL parsing, SQL query building, and engine-specific behavior.

## Development

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
```

Prefer focused crates under `crates/` for implementation and keep the `use-database` facade thin.
