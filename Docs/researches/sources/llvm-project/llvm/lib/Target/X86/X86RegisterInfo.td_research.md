# Research: sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.td

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.td`
- Purpose: TableGen source of the X86 register file. It defines physical registers, subregister indices, aliases, DWARF mappings, register classes, allocation order, and register categories used to generate `X86GenRegisterInfo`.
- Important symbols/configuration:
  - Base record `X86Reg` and subregister indices such as `sub_8bit`, `sub_8bit_hi`, `sub_16bit`, `sub_32bit`, `sub_xmm`, `sub_ymm`, mask-pair indices.
  - Register families:
    - classic GPRs (`AL`..`R15`, `RIP`);
    - APX EGPRs (`R16`..`R31` plus byte/word/dword/artificial high pieces);
    - MMX, XMM/YMM/ZMM, mask `K0`..`K7`, AMX tiles `TMM0`..`TMM7`;
    - flags/control/segment/debug/control/CET `SSP`.
  - Artificial registers like `SIH`, `HAX`, `R8WH` model upper byte/word pieces for subregister composition.
  - Register classes encode allocation order and constraints: `GR8/16/32/64`, `*_NOREX`, `*_NOREX2`, `*_NOSP`, `LOW32_ADDR_ACCESS`, vector/scalar FP classes, mask classes, `TILE`.
  - `AltOrders` / `AltOrderSelect` capture mode-dependent allocation order, especially to avoid high-byte regs in 64-bit mode.
  - `PositionOrder` separates register numbering/layout groups for APX, AVX-512, AMX.
  - Register categories `FixedRegisters` and `GeneralPurposeRegisters` feed higher-level policy.
- Dependencies visible here:
  - Pure TableGen description, but it is clearly consumed by generated register-info code and by backend code that refers to class IDs and register enums.
- Integration role:
  - Canonical ABI/register topology source for the X86 backend.
  - Drives enum values, alias maps, register-class membership, spill/size metadata, and allocator ordering.
  - The numbering/order assumptions are used directly in `X86RegisterInfo.cpp` static assertions for supported-register counting.
- Risks:
  - Register ordering is semantically significant for allocation cost and supported-register range cutoffs.
  - APX/REX2 extensions increase complexity; mismatches between `*_NOREX2` classes and runtime feature gating would be subtle.
  - `GR64` intentionally includes `RIP`, with an inline FIXME noting this causes downstream special cases.
- Study notes:
  - Read this as data that explains many branch conditions in `X86RegisterInfo.cpp`.
  - The comments around cost/order policy for callee-saved vs caller-saved vs short-encoding registers are important context for allocator behavior.
