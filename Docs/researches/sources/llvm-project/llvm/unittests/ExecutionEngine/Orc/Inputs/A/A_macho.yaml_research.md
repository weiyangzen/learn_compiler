# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_macho.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_macho.yaml`
- Purpose: YAML description of a fat Mach-O dylib fixture exporting `sayA`.
- Important contents: three slices are present: x86_64, arm64, and arm64e. Each slice has `@rpath/libA.dylib` as `LC_ID_DYLIB`, exports `_sayA`, imports `_printf`, includes stub/GOT or auth-stub/auth-got sections, chained fixups, function starts, and unwind info.
- Dependencies: Mach-O load commands (`LC_SEGMENT_64`, `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_LOAD_DYLIB`, `LC_CODE_SIGNATURE` on arm64 variants) and platform-specific slice metadata.
- Integration role: cross-architecture Mach-O fixture for tests that need deterministic dylib metadata, exported symbol trie contents, and fixup encodings.
- Risks / study notes: arm64e slice includes authenticated pointer sections (`__auth_stubs`, `__auth_got`), so tests using this fixture may implicitly depend on pointer-auth-aware handling. The fixture is fat, so consumers must pick the correct slice rather than treating it as a single-image file.
