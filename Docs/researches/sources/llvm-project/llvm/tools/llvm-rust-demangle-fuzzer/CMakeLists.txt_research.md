# Research: sources/llvm-project/llvm/tools/llvm-rust-demangle-fuzzer/CMakeLists.txt

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-rust-demangle-fuzzer/CMakeLists.txt`
- Defines the Rust demangler fuzzer target, linking `Demangle`, `FuzzerCLI`, and `Support`, with a dummy main for non-libFuzzer builds.
- Integration note: the `DUMMY_MAIN` pattern lets LLVM test the harness without depending on libFuzzer at link time.
