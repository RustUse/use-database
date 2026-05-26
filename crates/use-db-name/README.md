# use-db-name

Strongly typed database identifier/name wrappers.

This crate is part of the use-database facade workspace. It provides small,
engine-neutral vocabulary types and metadata containers. It does not connect to
databases, execute queries, run migrations, parse SQL, or model engine-specific
behavior.

## Example

~~~rust
use use_db_name::{DatabaseName, TableName};

let database = DatabaseName::new("app").expect("valid database name");
let table = TableName::new("users").expect("valid table name");

assert_eq!(database.as_str(), "app");
assert_eq!(table.to_string(), "users");
~~~
