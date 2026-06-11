# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/common/data_source_descriptor.pz.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/common/data_source_descriptor.pz.rs`
This manually curated binding exposes only a small subset of `DataSourceDescriptor`, notably `name`, stop/start flags, incremental-state-clear support, and nested `track_event_descriptor`. It is a direct dependency of `data_source.rs::register()`, which uses it to describe the Rust data source to Perfetto. Study note: because it is intentionally incomplete, adding new descriptor features requires manual field surfacing here, and any field-number/type mismatch would break registration ABI.
