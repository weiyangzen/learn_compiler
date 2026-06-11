# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.cpp`
- Implements value translation and emission for the MIPS ELF ABI flags section.
- `getFpABIValue()` maps internal `FpABIKind` states to `GNU_MIPS_ABI_FP_*` constants, with special handling for O32 + 64-bit FP mode and odd single-precision register usage.
- `getFpABIString()` only supports textual names for `XX`, `32`, and `64`; unsupported values intentionally trap via `llvm_unreachable()`.
- `operator<<(MCStreamer&, MipsABIFlagsSection&)` serializes the ELF ABI flags record field-by-field in ABI-defined order.
- Integration role: used when emitting ELF metadata that communicates ISA level, register sizes, ASE usage, and FP ABI to linkers/tools.
- Risk: the textual/string API is deliberately incomplete; callers must not request unsupported kinds like `SOFT`/`SINGLE` here.
