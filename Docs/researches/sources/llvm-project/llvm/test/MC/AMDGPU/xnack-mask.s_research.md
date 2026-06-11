# Research: sources/llvm-project/llvm/test/MC/AMDGPU/xnack-mask.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/xnack-mask.s`
- Purpose/config: register-availability test for `xnack_mask`, `xnack_mask_lo`, and `xnack_mask_hi`, negative on older/non-`xnack` targets and positive on `stoney -mattr=+xnack`.
- Key coverage/integration/risk: checks both availability and width correctness (`b64` vs `b32` forms); protects special-register namespace gating from silently accepting wrong-width operands.
