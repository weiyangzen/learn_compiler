# Research: sources/perfetto/tools/test_gen_amalgamated.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/test_gen_amalgamated.py`
- Purpose: regression test for the amalgamated SDK generator, verifying dependency consistency, output generation, and standalone C++ compilation.
- Important symbols/config: `GN_ARGS` enables generator/embedder mode; `check_amalgamated_dependencies()` compares dumped dependency sets across Android/Linux/mac; `check_amalgamated_build()` compiles `perfetto.cc` plus `test/client_api_example.cc`.
- Dependencies/integration: calls `tools/gen_amalgamated`, platform compiler (`clang++` or LLVM path from `linux_find_llvm.py`), and removes `out/amalgamated` afterward.
- Risks/study notes: dependency comparison is exact-string based, so OS-specific intentional differences would fail; uses `assert False` for subprocess errors rather than richer diagnostics.
