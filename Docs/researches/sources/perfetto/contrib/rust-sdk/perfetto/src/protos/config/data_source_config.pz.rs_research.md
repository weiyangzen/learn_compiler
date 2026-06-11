# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/config/data_source_config.pz.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/config/data_source_config.pz.rs`
This manually scoped `DataSourceConfig` binding exposes a limited but important set of config fields, including `name`, buffer policy, session metadata, `track_event_config`, and a test-only `for_testing` payload. It is relevant both to consumer-side trace config construction in tests and to setup callbacks that may eventually decode config bytes. Because it is partial, unsupported upstream fields are invisible here; also note that fields with special protobuf encodings would rely on the generic macro machinery.
