# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/mask.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/mask.s`
- Purpose: instruction-table regression for vector mask-producing and mask-consuming operations on `sifive-x280`.
- Important configuration: `RUN:` uses `-mcpu=sifive-x280 -iterations=1 -instruction-tables=full`; the body sets `e32,m1` then exercises integer mask compares, FP mask compares, `vmadc/vmsbc`, `vfirst.m`, `vpopc.m` (printed as `vcpop.m` in checks), `viota.m`, and prefix/suffix mask ops `vmsbf/m/sif/msof`.
- Dependencies: vector instruction support, SiFive scheduling/resource tables exposed under `sifive-x280`, FileCheck.
- Integration role: validates detailed per-opcode instruction-table metadata, especially LLVM opcode names and vector resource slices such as `VA1[1,3]` plus `VCQ`.
- Risks: this is single-configuration only (`e32,m1`), so behavior across other SEW/LMUL settings is not checked here.
- Study notes: the checks reveal opcode aliasing/canonicalization, for example `vmsgt*` and `vmsge*` source forms being reported as the underlying `vmslt*`/`vmsle*` style opcodes.
