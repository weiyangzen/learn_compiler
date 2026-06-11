# Research: sources/llvm-project/llvm/utils/llvm-locstats/CMakeLists.txt

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-locstats/CMakeLists.txt`
- Purpose: builds the `llvm-locstats` utility as a copied Python script target when utils/tools are enabled.
- Important symbols/config: custom command copying `llvm-locstats.py` to `${LLVM_TOOLS_BINARY_DIR}/llvm-locstats`, target dependency on `llvm-dwarfdump`, conditional `EXCLUDE_FROM_ALL`.
- Dependencies: LLVM CMake vars `LLVM_INCLUDE_UTILS`, `LLVM_INCLUDE_TOOLS`, `LLVM_BUILD_TOOLS`.
- Integration role: installs a runnable script into the tools binary dir adjacent to `llvm-dwarfdump`.
- Risks: copy-only packaging means no shebang rewriting or dependency vendoring; tool assumes runtime Python availability.
- Study notes: target exists mostly as deployment glue, not compilation.
