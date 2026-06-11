# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/invalid-macho-build-version.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/invalid-macho-build-version.yaml`
Purpose: negative Mach-O test where `LC_BUILD_VERSION` has invalid sizing (`cmdsize: 80`, `ntools: 0`) relative to expected structure. Integration role is parser robustness/error handling for private-header dumping. Risk is only diagnostic-path drift.
