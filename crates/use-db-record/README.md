# use-db-record

Record, document, and entity identifiers, keys, versions, status, and references.

This crate is part of the use-database facade workspace. It provides small,
engine-neutral vocabulary types and metadata containers. It does not connect to
databases, execute queries, run migrations, parse SQL, or model engine-specific
behavior.

## Example

~~~rust
use use_db_record::{RecordId, RecordRef};

let reference = RecordRef::new(RecordId::new("42").expect("valid record id"));
assert_eq!(reference.id().as_str(), "42");
~~~
