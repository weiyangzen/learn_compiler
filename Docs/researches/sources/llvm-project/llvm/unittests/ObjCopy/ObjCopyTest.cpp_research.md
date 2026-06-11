# Research: sources/llvm-project/llvm/unittests/ObjCopy/ObjCopyTest.cpp

Source group: `group-007252-a0565779aa0d`
Grouped report: `Docs/researches/groups/group-007252-a0565779aa0d_research.md`

## `sources/llvm-project/llvm/unittests/ObjCopy/ObjCopyTest.cpp`
- Purpose: tests in-memory `objcopy` operations across COFF, ELF, Mach-O, and Wasm using YAML-generated object files.
- Important symbols: YAML fixtures (`SimpleFile*YAML`), `createObjectFileFromYamlDescription`, `callObjCopy`, `hasSection`, `checkSectionData`, and scenario helpers for copy/add/update/remove section flows.
- Dependencies: `objcopy::executeObjcopyOnBinary`, `ConfigManager`, `ObjectFile`, `yaml2ObjectFile`, `createBinary`, and matcher infrastructure via `NameOrPattern`.
- Integration role: validates front-door objcopy API behavior without shelling out or touching filesystem objects, covering cross-format section edits and round-trip binary creation.
- Risks: tests only exercise simple objects and happy-path payload edits; Mach-O requires special section naming (`"__TEXT," + name`) inside config, so format-specific naming conventions are embedded in the helper.
- Study notes: useful for learning objcopy config plumbing: additions go through `Config.Common.AddSection`, updates through `UpdateSection`, removals through `ToRemove.addMatcher(...)`; verification re-parses the output binary rather than trusting the write call.
