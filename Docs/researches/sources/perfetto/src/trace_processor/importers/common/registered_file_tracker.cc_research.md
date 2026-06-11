# Research: sources/perfetto/src/trace_processor/importers/common/registered_file_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/registered_file_tracker.cc`
Implements registration of external file blobs into `FileTable`, with duplicate-path rejection, content retention, and ELF-specific indexing into `ElfFileTable`. It interns file names, stores `TraceBlob` content indexed by `file_id`, probes binaries with `elf::GetBinaryInfo`, and indexes build IDs for later lookup. Integration role is enabling symbolization or ETM-style binary-aware processing from imported files. Risks: content is retained in memory, duplicate detection is path-string-based only, and malformed/non-ELF files silently skip ELF indexing.
