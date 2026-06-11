# Research: sources/llvm-project/llvm/test/MC/Xtensa/lit.local.cfg

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/lit.local.cfg`
This local lit config disables the Xtensa MC tests when the `Xtensa` backend is not built. It is pure test infrastructure and keeps unsupported builders from failing spuriously. Study note: like the PowerPC/AMDGPU/RISCV configs, it reflects LLVM’s target-availability gating pattern.
