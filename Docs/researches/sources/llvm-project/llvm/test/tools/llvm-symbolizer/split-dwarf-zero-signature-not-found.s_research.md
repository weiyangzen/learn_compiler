# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-zero-signature-not-found.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-zero-signature-not-found.s`
Purpose: regression for `.debug_cu_index` hash lookup when querying signature `0` and no matching DWP unit exists. Important config is the two-mode assembly: `MAIN` builds an object with CUs of `dwo_id` 0 and 1, while the DWP-form build omits CU 0 so an empty hash slot also contains zero bits. Dependencies are split-DWARF package lookup and CU-index probing logic. Integration role is crash-prevention and correct “not found” behavior; risk is false matches against empty slots.
