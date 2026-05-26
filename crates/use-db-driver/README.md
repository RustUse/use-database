# use-db-driver

Driver names, versions, capabilities, backend names, backend kinds, and backend features.

This crate is part of the use-database facade workspace. It provides small,
engine-neutral vocabulary types and metadata containers. It does not connect to
databases, execute queries, run migrations, parse SQL, or model engine-specific
behavior.

## Example

~~~rust
use use_db_driver::{BackendKind, DriverName};

let driver = DriverName::new("postgres").expect("valid driver name");
assert_eq!(driver.as_str(), "postgres");
assert_eq!(BackendKind::Sql, BackendKind::default());
~~~
