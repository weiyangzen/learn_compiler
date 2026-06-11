# Research: sources/llvm-project/llvm/test/MC/Mips/mips64eb-fixups.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64eb-fixups.s`
Purpose: validates big-endian object encoding of local-label difference expressions emitted via `.2byte/.4byte/.8byte`.
Important symbols/configuration: section `.fixups`; symbolic diffs `$diff0..2` from `$loc0`; checked with `llvm-readobj -S --sd`; expected `AddressSize: 64bit`.
Dependencies/integration: covers assembler expression evaluation, endianness, width truncation/extension, and section-data emission.
Risks: byte-level checks are exact and endian-specific.
Study notes: the emitted data shows 1-, 2-, and 3-byte distances serialized into 16/32/64-bit fields in big-endian order.
