# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/buffer-op-swz-operand.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/buffer-op-swz-operand.s`

- Purpose: AMDGPU `llvm-mca` regression for a buffer load/store pair on `gfx950`, including an `offen` address mode and a large immediate offset on the load.
- Important symbols: `buffer_load_dwordx4 v[30:33], v4, s[0:3], 0, offen offset:4092` and `buffer_store_dword v0, v1, s[0:3], 0 offen`.
- Dependencies/config: `llvm-mca -mtriple=amdgcn-amd-amdhsa -mcpu=gfx950`; checks expect both ops to be `1 uOp`, latency `80`, and to consume only `HWVMEM`.
- Integration role: validates VMEM-side modeling for this operand form, likely ensuring the swizzled/offset syntax is accepted and mapped to the right resource class.
- Risks: narrow coverage; it proves only these two encodings on one GPU model. Both instructions are marked `HasSideEffects`, so renaming or parser changes could alter textual output.
- Study notes: despite being different directions, load and store are modeled symmetrically here: same latency, same throughput, same VMEM pressure.
