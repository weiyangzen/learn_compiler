# Research: sources/perfetto/src/trace_processor/util/tar_writer.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/tar_writer.h`
Purpose: declaration and format notes for the TAR writer.

Important symbols/configuration: documents deliberate choice of uncompressed POSIX ustar. Defines packed `TarHeader` layout with `static_assert(sizeof(TarHeader) == 512)`. Public methods are `AddFile` and `AddFileFromPath`.

Dependencies/integration: standalone utility for producing portable bundles/archives.

Risks/study notes: comments say “supports files up to ~8GB,” but actual limits depend on 11-digit octal size encoding and consumer compatibility. There is no explicit finalize/close API; destructor is part of the protocol.
