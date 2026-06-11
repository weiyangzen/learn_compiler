# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/ASanStackFrameLayoutTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/ASanStackFrameLayoutTest.cpp`

- Purpose: validates stack variable packing and shadow-byte encoding produced by `ComputeASanStackFrameLayout`, `ComputeASanStackFrameDescription`, `GetShadowBytes`, and `GetShadowBytesAfterScope`.
- Important symbols:
  - `ShadowBytesToString`: renders ASan shadow markers into compact strings using `L/R/M/S` and raw byte counts.
  - `TEST_LAYOUT`: macro that computes layout and checks frame description plus normal and after-scope shadow bytes.
  - `VAR`: macro generating `ASanStackVariableDescription` fixtures with name/size/lifetime/alignment/line info.
- Dependencies/configuration: depends on `ASanStackFrameLayout.h`, `ArrayRef`, `SmallVector`, and ASan magic constants like `kAsanStackLeftRedzoneMagic`, `kAsanStackUseAfterScopeMagic`.
- Integration role: locks down ABI-relevant sanitizer frame layout details: redzone sizing, alignment handling, variable ordering, line-number formatting in descriptions, and use-after-scope poisoning behavior across granularities 8 and 32.
- Risks:
  - tests rely on exact textual encodings of shadow bytes, so even benign layout heuristic changes require broad fixture updates;
  - coverage is table-driven and strong for scalar cases, but visible tests do not probe nontrivial target data layouts or mixed-address-space scenarios.
- Study notes: compare `a8_1`, `a16_1`, `a41_1`, `a105_1`, `a200_1` across granularities to see when partial-byte counts become `0/1/8/9/16` textual fragments and when after-scope bytes flip to `S`.
