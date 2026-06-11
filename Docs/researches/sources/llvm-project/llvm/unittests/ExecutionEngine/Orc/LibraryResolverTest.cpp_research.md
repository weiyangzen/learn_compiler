# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LibraryResolverTest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/LibraryResolverTest.cpp`
- Purpose: integration-heavy test suite for target-process library scanning, path normalization/substitution, symbol enumeration, and multi-library resolution.
- Important symbols/config: `LibraryTestEnvironment` converts YAML fixtures in `Inputs/{A,B,C,Z}` into real dylibs/so files under a unique temp dir; helpers `libPath`, `withext`, `platformSymbolName`, `matchesEitherUnderscore`, `endsWith`, `toRefs`.
- Dependencies: `LibraryResolver`, `LibraryScanner`, `yaml2obj` via `yaml::convertYAML`, filesystem/path APIs, MachO YAML support, `JITTargetMachineBuilder` for host gating.
- Integration role: validates end-to-end resolver behavior against realistic generated binaries, including exports-only enumeration, inclusion of undefineds, `LibraryResolutionDriver`, `PathResolver`, `DylibSubstitutor`, `DylibResolver`, symlink/cache behavior, and platform-specific `@loader_path` or `$ORIGIN`.
- Risks: strongly host- and format-dependent; only Mach-O and x86_64 ELF are enabled. Tests rely on temporary filesystem semantics, realpath behavior, symlink support, and fixture correctness.
- Study notes: `getYamlFilePlatformExt` selects `_macho` or `_linux`, and the tests normalize underscore prefixes to avoid Mach-O vs ELF symbol-name differences.
