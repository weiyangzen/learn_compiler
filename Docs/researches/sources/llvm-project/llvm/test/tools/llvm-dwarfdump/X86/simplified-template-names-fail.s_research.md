# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/simplified-template-names-fail.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/simplified-template-names-fail.s`
Purpose: negative verifier test for simplified template names encoded with `_STN|...`. Important symbols are structure type name `_STN|t1|<it>`, one template type parameter referencing the base type `int`, and the expected diagnostic showing original `t1<it>` versus reconstituted `t1<int>`. Dependencies are template-name reconstitution logic in `llvm-dwarfdump --verify`. Integration role is validation that simplified-template metadata is internally consistent. Risk: exact diagnostic wording and the reconstruction algorithm are both part of the test contract.
