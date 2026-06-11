# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx9.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx9.s`
- Purpose: gfx9 counterpart where an all-zero descriptor authored via directives truly round-trips to a 64-byte zero block. It assembles, disassembles back to directives, reassembles, and diffs successfully.
- Dependencies/integration/risk/study notes: Important difference from gfx10 is the absence of forced nonzero forward-progress bits. Study it together with the raw-zero fixture to see where directive-based and byte-based encodings coincide.
