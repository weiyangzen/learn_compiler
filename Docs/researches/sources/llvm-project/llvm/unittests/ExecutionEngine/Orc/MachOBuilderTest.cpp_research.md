# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/MachOBuilderTest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/MachOBuilderTest.cpp`
- Purpose: targeted regression test for `MachOBuilder` load-command emission.
- Important symbols: `MachOBuilder<MachO64LE>`, `addLoadCommand<MachO::LC_UUID>`, helper `parseMachO`.
- Dependencies: Mach-O binary format headers and `object::MachOObjectFile` parser.
- Integration role: confirms `layout` and `write` produce a parseable object whose UUID matches the emitted bytes.
- Risks: narrow coverage; it validates only `LC_UUID` on a 64-bit little-endian object file.
- Study notes: this is a good entry point for understanding builder round-tripping because it avoids sections/relocations and focuses on header/load-command correctness.
