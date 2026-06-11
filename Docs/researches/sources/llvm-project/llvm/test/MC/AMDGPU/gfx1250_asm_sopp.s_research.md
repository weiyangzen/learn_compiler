# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sopp.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_sopp.s`
Purpose: validates GFX1250 SOPP additions and new wait/control instructions, plus selected message/barrier encodings.

Important symbols/configuration: tests `s_wait_asynccnt`, `s_wait_tensorcnt`, `s_wait_xcnt`, `s_setprio_inc_wg`, `s_set_vgpr_msb`, `s_monitor_sleep`, `s_sendmsg(_rtn_b32)` with a new message ID, and `s_barrier_wait`.

Dependencies: `llvm-mc`/`FileCheck`; some lines include inline comments from prior encodings, but the active checks use canonical GFX1250 forms.

Integration role: exercises newly added control/synchronization instructions and confirms `gfx1200` rejects them or the new message IDs.

Risks: count-field width and immediate-range packing are easy to break, especially for wait instructions that often reuse overlapping encodings. Message ID tables are another sensitive point.

Study notes: the file mixes raw encoding-only checks and full mnemonic+encoding checks. Negative barrier IDs are explicitly accepted for `s_barrier_wait`.
