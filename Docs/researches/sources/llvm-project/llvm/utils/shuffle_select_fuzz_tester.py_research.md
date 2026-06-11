# Research: sources/llvm-project/llvm/utils/shuffle_select_fuzz_tester.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/shuffle_select_fuzz_tester.py`
- Purpose: generates fuzz IR for random trees of `shufflevector` plus optional `select`/zero-merge operations, again with a runtime checker that traps on mismatches.
- Key symbols/config: small IR model classes `Type`, `Value`, `Instruction`, `ShufInstr`, and `SelectInstr`; probabilities `SHUF_UNDEF_POS`, `SEL_UNDEF_POS`, `ADD_SEL_POS`, and `MERGE_SEL_POS` control generator shape; `gen_insts()` reduces a list of inputs to one result value.
- Dependencies / risks / study notes: generator correctness depends on Python-side `calc_value()` matching LLVM semantics; emits direct `icmp`/`fcmp` checks on scalar extracts; useful study point is how it models both shuffle and select as lane-wise symbolic transforms.
