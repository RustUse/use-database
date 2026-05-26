# use-database

Thin facade crate for primitive RustUse database vocabulary.

This crate is part of the use-database facade workspace. It provides small,
engine-neutral vocabulary types and metadata containers. It does not connect to
databases, execute queries, run migrations, parse SQL, or model engine-specific
behavior.

## Example

~~~rust
# #[cfg(feature = "full")]
# {
use use_database::{DatabaseName, PageRequest, TableName};

let database = DatabaseName::new("app").expect("valid database name");
let table = TableName::new("users").expect("valid table name");
let page = PageRequest::new(1, 50);

assert_eq!(database.as_str(), "app");
assert_eq!(table.as_str(), "users");
assert_eq!(page.per_page(), 50);
# }
~~~
