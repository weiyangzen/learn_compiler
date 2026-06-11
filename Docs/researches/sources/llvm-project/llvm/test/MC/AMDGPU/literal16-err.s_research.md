# Research: sources/llvm-project/llvm/test/MC/AMDGPU/literal16-err.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/literal16-err.s`
Negative test for half-precision literal parsing on `tonga`. It checks out-of-range integer and oversized hex literal rejection for `v_add_f16`, plus 64-bit-sized literals rejected in 32-bit operand contexts like `v_add_f32` and `v_and_b32`. The core dependency is `not llvm-mc` with `NOVI` diagnostic matching. Study note: this file defines the rejection boundary for literal width/truncation before the richer accepted cases in `literal16.s`.
