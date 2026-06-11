# Research: sources/llvm-project/llvm/test/MC/X86/apx/shr-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-att.s`
- Purpose: AT&T-syntax APX test for logical right shift `shr`.
- Important symbols/config: same structural matrix as `shl-att.s` but with `shr` opcodes (`/5` group, e.g. `0xeb`, `0xea`, `0xe9` in ModRM); includes `{nf}`, APX 3-operand, memory forms, imm8, `%cl`, and implicit 1; `ERROR-COUNT-94`.
- Dependencies/integration: MC encoding and APX availability checks.
- Risks: because the file is parallel to `shl-att.s`, copy-paste drift is a risk; only exact byte checks guarantee the opcode selector actually changed.
- Study notes: compare against `shl` to isolate the opcode-group change while EVEX APX structure stays constant.
