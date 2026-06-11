# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/valid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/valid.s`
Purpose: positive suite for r5, extending earlier revisions with `eretnc` and EVA/extended-offset acceptance.
Important symbols/configuration: new checked opcode is `eretnc`; several loads in visible body use very large negative offsets like `-2147483649`, indicating assembler acceptance paths beyond plain 16-bit signed immediates for some mnemonics in r5.
Dependencies/integration: reuses all prior r2/r3 coverage plus r5-specific feature enablement.
Risks: the huge-offset cases are subtle and could reflect aliasing or alternative addressing semantics; without adjacent implementation files, interpretation should stay limited to “accepted by assembler”.
Study notes: compare directly against r3 valid file to spot the true r5 delta: `eretnc` and expanded accepted operand forms.
