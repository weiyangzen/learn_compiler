# Research: sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-att.s`
Purpose: AT&T-syntax encoding coverage for AMX FP8 instructions. Important instructions are `tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, and `tdphf8ps`; `--show-encoding` pins VEX bytes for two register triplets. Risk: small file but exact opcode-map coverage. Study note: it pairs directly with the Intel-syntax variant to show syntax changes do not alter bytes.
