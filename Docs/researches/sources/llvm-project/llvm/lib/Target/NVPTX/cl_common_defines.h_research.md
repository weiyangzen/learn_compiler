# Research: sources/llvm-project/llvm/lib/Target/NVPTX/cl_common_defines.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/cl_common_defines.h`
- Purpose: shared OpenCL-style constants consumed by both kernel code and the NVPTX backend, especially image format, sampler encoding, and fence flags.
- Important symbols: channel-order enum values (`CLK_R`, `CLK_RGBA`, etc.), `clk_channel_type`, `clk_sampler_type`, and fence macros `CLK_LOCAL_MEM_FENCE` / `CLK_GLOBAL_MEM_FENCE`.
- Integration: acts like an ABI contract header. Numeric values and bit layouts must stay stable because generated code and runtime-facing kernel code both interpret them.
- Risks: behavior varies by `__NV_CL_C_VERSION` preprocessor gates, and the file uses global enums/macros without namespacing, so collisions are possible in mixed include environments.
- Study notes: sampler encoding is explicitly bitfield-based, with `__CLK_*_BASE`, `*_MASK`, and `*_BITS` constants documenting how address/filter/mip/normalization bits pack into a single value.
