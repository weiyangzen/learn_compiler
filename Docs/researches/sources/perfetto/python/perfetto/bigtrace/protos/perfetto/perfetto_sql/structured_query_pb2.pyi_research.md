# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.pyi

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.pyi`
- Type stub for `structured_query_pb2.py`; exposes message fields, enum constants, constructor signatures, and repeated/container types for static analysis.
- Clarifies Python-side shapes that are implicit at runtime: repeated scalar/composite containers, mapping-friendly constructors, and recursive references such as `inner_query` and `IntervalIntersect.base`.
- Dependency surface is `google.protobuf` typing helpers plus standard typing aliases; no runtime logic.
- Study note: the stub is the quickest way to understand field names and constructor contracts without decoding the serialized descriptor blob in the generated `.py`.
