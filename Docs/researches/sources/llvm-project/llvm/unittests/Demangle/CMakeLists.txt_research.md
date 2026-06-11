# Research: sources/llvm-project/llvm/unittests/Demangle/CMakeLists.txt

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/Demangle/CMakeLists.txt`
- **Purpose:** Declares the `DemangleTests` unittest target and its source list.
- **Important symbols/configuration:** Links `Demangle` and `Support`; compiles six test sources covering generic, D, Itanium, output buffer, partial demangle, and Rust paths.
- **Dependencies:** LLVM demangling library plus support utilities.
- **Integration role:** Centralizes demangler-focused tests into one target.
- **Risks:** Straightforward build glue; source list must stay aligned with test files.
- **Study notes:** Signals the demangler test surface is intentionally split by ABI/language family.
