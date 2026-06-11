# Research: sources/llvm-project/llvm/tools/dsymutil/BinaryHolder.cpp

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/BinaryHolder.cpp`
Purpose: implementation of dsymutil’s binary/object/archive cache layer, with support for regular objects, static archives, and Mach-O universal (“fat”) binaries. Important symbols are `getArchiveAndObjectName`, `isArchive`, `getMachOFatMemoryBuffers`, `ArchiveEntry::load/getObjectEntry`, `ObjectEntry::load/getObject/getObjects`, and `BinaryHolder::{getObjectEntry,eraseObjectEntry,clear}`; dependencies are LLVM VFS, `MemoryBuffer`, `ObjectFile`, `Archive`, `MachOUniversalBinary`, `Triple`, and `WithColor`; risks/study notes: archive member cache keys include timestamp, object/archive refcounts are manual, timestamp mismatch only warns, and locking is per-cache with separate mutexes rather than a single global lock.
