# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r5/invalid.s`
Purpose: broad r5 semantic-negative suite covering immediates, registers, CP0 select fields, and memory operand validation.
Important symbols/configuration: rejects invalid `cache/pref`, `drotr32`, `jalr.hb`, `dmtc0/dmfc0` select values outside 3 bits, invalid GPR/FPR/CPR numbers (`$32`, `$f32`), and memory offsets outside signed 16-bit range for `ldc1/sdc1/lwc1/swc1/ldc2/sdc2/lwc2/swc2`.
Dependencies/integration: stresses parser/register validation and memory operand constraints across coprocessor load/store families.
Risks: dense and repetitive; easy to miss if one instruction family changes message wording.
Study notes: best single file here for operand-validation behavior on loads/stores and CP0 select operands.
