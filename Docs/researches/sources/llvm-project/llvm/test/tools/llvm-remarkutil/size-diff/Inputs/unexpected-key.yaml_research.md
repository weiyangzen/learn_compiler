# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/unexpected-key.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/size-diff/Inputs/unexpected-key.yaml`
Purpose: Negative schema test for wrong arg key names.

Important symbols/configuration: `InstructionCount` remark uses `Wrong: '1'` instead of `NumInstructions`.

Dependencies: LLVM remark YAML schema plus key validation.

Integration role: Ensures size-diff logic rejects unknown arg shapes rather than misreading them.

Risks: Loose parsers may accept the record but compute nonsense.

Study notes: Distinguishes “invalid value” from “invalid key”.
