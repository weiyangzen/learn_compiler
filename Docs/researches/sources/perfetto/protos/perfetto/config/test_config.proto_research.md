# Research: sources/perfetto/protos/perfetto/config/test_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/test_config.proto`
Fake-producer test schema with `TestConfig` and a broad `DummyFields` submessage covering many scalar wire types. Purpose is exercising producer behavior and protobuf encoding coverage: message count/rate/size, seeded pseudo-random payloads, initial batch behavior, and typed field serialization. Good study target for ABI/wire-format tests because it intentionally spans numeric/string/bytes encodings.
