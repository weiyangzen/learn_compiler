# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-mmx.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-mmx.s`
Purpose: broad MMX scheduling/resource regression suite for Znver4, covering state-management, move, pack, arithmetic, compare, multiply, shift, unpack, and logic instructions.

Important symbols/configuration: same `RUN`; starts with `emms`, then mixes register and memory forms for classic MMX ops (`movd/movq`, `pack*`, `padd*`, `psub*`, `pmul*`, `punpck*`, `pxor`, shifts with immediate/reg/memory operands).

Dependencies/integration: exercises the MMX/X87-adjacent part of the Znver4 model, including FP pipelines (`Zn4FP*`, `Zn4FP45`, `Zn4FPSt`) plus LSU/load/store resources for memory operands and stores.

Observed model behavior: most MMX ALU ops are `1` uOp with register throughput `0.25` or `0.50`; memory forms usually keep `1` uOp but add `MayLoad` and latency `8` or `10`. `movd %eax,%mm2` and `movq %rax,%mm2` are `2` uOps, while MMX stores mark `MayStore` and sometimes `HasSideEffects`. `emms` is modeled as side-effecting, `1` uOp, latency `2`. Resource tables show heavy FP-domain usage rather than integer ALUs for most MMX compute ops.

Risks/study notes: this file is dense and likely sensitive to any MMX-domain cleanup in the scheduler model. It is also a useful map of how LLVM still routes legacy MMX through FP resources on Znver4.
