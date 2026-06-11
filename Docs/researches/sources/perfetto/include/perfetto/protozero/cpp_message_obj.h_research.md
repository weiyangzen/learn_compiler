# Research: sources/perfetto/include/perfetto/protozero/cpp_message_obj.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/cpp_message_obj.h`
Base class for non-zero-copy generated `.gen.h` C++ message objects. It standardizes `SerializeAsString`, `SerializeAsArray`, and `ParseFromArray`, with a convenience `ParseFromString`. Integration role is the full-object protobuf API, distinct from the pbzero append-only path.
