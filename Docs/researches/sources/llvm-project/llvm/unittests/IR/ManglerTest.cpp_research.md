# Research: sources/llvm-project/llvm/unittests/IR/ManglerTest.cpp

Source group: `group-007248-0ce7d16479ed`
Grouped report: `Docs/researches/groups/group-007248-0ce7d16479ed_research.md`

## `sources/llvm-project/llvm/unittests/IR/ManglerTest.cpp`
- Purpose: checks symbol mangling across object formats/ABIs and validates Arm64EC mangled-name detection, demangling, and round-tripping.
- Important symbols/configuration: helpers `mangleStr()` and `mangleFunc()` drive `Mangler::getNameWithPrefix`; tests vary `DataLayout`, linkage, and calling convention to inspect exact external/private symbol spellings and Windows x86/x64 calling-convention suffix rules.
- Dependencies: `llvm/IR/Mangler.h`, `CallingConv`, `DataLayout`, `GlobalValue`, and `Module`. Platform behavior is encoded entirely through `DataLayout` strings such as `m:o`, `m:x-p:32:32`, `m:w-p:64:64`, `m:a`, and `m:l`.
- Integration role: ABI-sensitive guardrail for frontends/backends/tooling that must emit the correct linker-visible symbol names, including private-symbol prefixes and Windows CC mangling.
- Risks: expected mangled names are exact-string tests, so any ABI policy change shows up immediately; byte-count suffixes for stdcall/vectorcall are tied to the helper’s fixed three-`i32` signature; `?`-prefixed names intentionally bypass extra CC mangling on Windows and Arm64EC logic refuses double-mangling/double-demangling.
- Study notes: this is the most directly ABI/binary-tooling-relevant file in the group; the Arm64EC section is effectively a round-trip oracle for `isArm64ECMangledFunctionName`, `getArm64ECMangledFunctionName`, and `getArm64ECDemangledFunctionName`.
