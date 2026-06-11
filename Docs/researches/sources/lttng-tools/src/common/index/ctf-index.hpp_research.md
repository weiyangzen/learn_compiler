# Research: sources/lttng-tools/src/common/index/ctf-index.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/index/ctf-index.hpp`
- Purpose: defines the on-disk CTF packet index header/record layout and version mapping helpers.
- Important symbols/config: `CTF_INDEX_MAGIC`, version constants, packed structs `ctf_packet_index_file_hdr` and `ctf_packet_index`, `ctf_packet_index_len`, `lttng_to_index_major/minor`, and header initializer.
- Dependencies/integration/risks: endian conversion is explicit: all fields are stored big-endian. Integration role is ABI-sensitive trace/index file format. Study note: minor version 0 omits later fields after `stream_id`; version-specific length calculation is central for compatibility.
