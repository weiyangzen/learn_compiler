# Research: sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.h`
Declares the data source plus helper `CreateStaticDeviceToInodeMap`, and mixes `ProbesDataSource` with `FileScanner::Delegate`. Key mutable state is current packet assembly (`current_trace_packet_`, `current_file_map_`, `current_block_device_id_`), scan queues, `seen_block_devices_`, config-driven scan knobs, injected shared `static_file_map_` and `LRUInodeCache`, and a weak factory for delayed scan continuation. Study note: `FillInodeEntry` is virtual specifically to support unit tests that intercept emitted values.
