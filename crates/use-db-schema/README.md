# use-db-schema

Schema references, namespaces, versions, objects, and metadata.

This crate is part of the use-database facade workspace. It provides small,
engine-neutral vocabulary types and metadata containers. It does not connect to
databases, execute queries, run migrations, parse SQL, or model engine-specific
behavior.

## Example

~~~rust
use use_db_name::SchemaName;
use use_db_schema::SchemaRef;

let schema = SchemaName::new("public").expect("valid schema");
let reference = SchemaRef::new(schema);

assert_eq!(reference.schema().as_str(), "public");
~~~
