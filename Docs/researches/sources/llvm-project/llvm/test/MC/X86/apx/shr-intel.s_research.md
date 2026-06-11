# Research: sources/llvm-project/llvm/test/MC/X86/apx/shr-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-intel.s`
- Purpose: Intel-syntax APX `shr` matrix.
- Important symbols/config: mirrors the AT&T `shr` coverage for immediates, `cl`, implicit-one, `{nf}`, non-destructive destinations, and complex memory addressing.
- Dependencies/integration: Intel parser/pretty-printer validation on top of the same MC encoding surface.
- Risks: same operand-order and high-arity printing risks as Intel `shl`.
- Study notes: if a failure appears only here and not in `shr-att.s`, it is likely syntax-layer rather than encoding-layer.
