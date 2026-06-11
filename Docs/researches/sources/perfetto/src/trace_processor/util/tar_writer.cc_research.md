# Research: sources/perfetto/src/trace_processor/util/tar_writer.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/tar_writer.cc`
Purpose: writes simple uncompressed POSIX ustar archives.

Important symbols/configuration: `TarWriter` can open by path or take ownership of an already-open `ScopedFile`. `AddFile` and `AddFileFromPath` write a 512-byte header plus content plus zero padding. Destructor always writes two zero blocks as end markers. `CreateAndWriteHeader` fills standard ustar fields and computes the checksum.

Dependencies/integration: uses Perfetto file utils/status macros and standard C formatting/time APIs.

Risks/study notes: archive finalization happens unconditionally in the destructor, so partially failed writers still append end markers. Filename validation is stricter than ustar allows because it rejects names longer than 99 chars instead of using the `prefix` field. File size formatting uses octal text sized for standard ustar limits.
