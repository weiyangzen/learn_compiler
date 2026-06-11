# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-scratch.s`
- Purpose: register-availability test for `flat_scratch`, `flat_scratch_lo`, and `flat_scratch_hi` in scalar move instructions across SI/CI/VI generations.
- Important symbols/config: `RUN` lines expect `-filetype=null` diagnostics on unsupported GPUs and `-show-encoding` matches on `hawaii` and `tonga`; valid forms are `s_mov_b64 flat_scratch, -1` and `s_mov_b32 flat_scratch_lo/hi, -1`, while size-mismatched moves are rejected.
- Integration/risk/study notes: this file guards special-register naming and operand-class validation in the AMDGPU register parser. The encoding differences between CI and VI also make it a compact reference for how these pseudo-named special registers map to physical encodings.
