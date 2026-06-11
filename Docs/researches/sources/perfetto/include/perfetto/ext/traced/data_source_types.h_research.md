# Research: sources/perfetto/include/perfetto/ext/traced/data_source_types.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/traced/data_source_types.h`
Holds basic traced-side filesystem identity types: `Inode`, `BlockDeviceID`, `InodeBlockPair`, and `InodeMapValue`. The use of `decltype(stat::st_ino/st_dev)` is ABI-conscious and avoids hardcoding ARM-incompatible typedefs. Risk/study point: `InodeFileMap_Entry_Type` is just `int32_t` here, so enum meaning comes from generated proto code not shown.
