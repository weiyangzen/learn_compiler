# Research: sources/perfetto/protos/perfetto/trace/filesystem/inode_file_map.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/filesystem/inode_file_map.proto`
Purpose: maps block-device inode numbers to filesystem paths. Key symbols: `InodeFileMap`, nested `Entry`, `Entry.Type`, `block_device_id`, `mount_points`, `entries`. Dependencies: self-contained. Integration role: auxiliary metadata for symbolizing/storage analysis from block traces or file references. Risks/study: multiple hardlinks are modeled as repeated `paths`; consumers should not assume one path per inode.
