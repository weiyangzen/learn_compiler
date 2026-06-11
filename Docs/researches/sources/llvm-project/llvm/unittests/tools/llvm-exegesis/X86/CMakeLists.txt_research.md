# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/CMakeLists.txt`
- Adds the largest target-specific exegesis test set, extra link components (`Core`, `Codegen`), optional `rt`, and `LLVMExegesisX86`.
- Includes coverage for benchmark results, aliasing, scheduling, snippet parsing/generation/repetition, subprocess memory, and target hooks.
- Integration role: main architecture-heavy test bundle; platform library conditionality (`HAVE_LIBRT`) is the main build wrinkle.
