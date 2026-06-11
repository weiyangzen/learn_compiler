# Research: sources/mold/third-party/blake3/c/blake3_impl.h

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_impl.h`
- Purpose: internal shared header defining flags, platform macros, constants, helper routines, and declarations for all portable/SIMD/TBB internals.
- Important configuration: architecture markers `IS_X86`, `IS_X86_64`, `IS_X86_32`, `IS_AARCH64`; `BLAKE3_USE_NEON` auto-enables on little-endian AArch64 unless overridden; `MAX_SIMD_DEGREE` is 16 on x86, 4 on NEON, else 1.
- Core constants/helpers: internal flags enum, `IV`, `MSG_SCHEDULE`, bit helpers `highest_one`, `popcnt`, `round_down_to_power_of_2`, counter split helpers, load/store helpers for little-endian words and CVs.
- Public internal ABI: declares dispatch functions, subtree compression helpers, portable implementations, ISA-specific implementations, and optional NEON/TBB entry points.
- Integration role: the C files and assembly backends all rely on this header for shared constants and identical function signatures; Rust FFI mirrors some of these layouts indirectly.
- Risks/study notes: this header is the main ABI authority for symbol signatures; any change to flags, `MAX_SIMD_DEGREE`, or struct assumptions elsewhere must stay synchronized across C, assembly, and Rust.
