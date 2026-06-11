# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/print_context.c

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/print_context.c`
Purpose: verifies `llvm-symbolizer --print-source-context-lines=5` prints surrounding source around a resolved location. Important symbols are `inc`, `main`, the copied prebuilt `Inputs/print_context.o`, and the expectation that line 3 is highlighted with nearby context lines 1–5. Dependencies are filesystem setup in RUN lines and location-independent debug info in the object. Integration role is output-format coverage for source-context printing; risk is sensitivity to exact source formatting and line numbering.
