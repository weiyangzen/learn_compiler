# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-exegesis/AArch64/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-exegesis/AArch64/BUILD.gn`
Builds `LLVMExegesisAArch64Tests` with symbolization/MC/object/support, `Target/AArch64`, internal `MCTargetDesc`, and exegesis libs; it also adds private include dirs. Role is AArch64 backend-specific exegesis testing. Risk/study: comments explicitly note tablegen-internal reach-in.
