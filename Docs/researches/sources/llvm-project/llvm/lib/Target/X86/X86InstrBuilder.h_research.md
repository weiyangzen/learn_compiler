# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrBuilder.h

Source group: `group-006621-ccd28b89b71d`
Grouped report: `Docs/researches/groups/group-006621-ccd28b89b71d_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrBuilder.h`

Purpose: small C++ helper header for constructing and decoding X86 machine-instruction memory operands in the canonical 5-operand form used by LLVM’s X86 backend.

Important symbols/configuration:
- `X86AddressMode` models a generalized X86 address: base register or frame index, `Scale`, `IndexReg`, `Disp`, optional `GlobalValue`, `GVOpFlags`, and `CP`.
- `X86AddressMode::getFullAddress()` serializes the address into `MachineOperand`s in backend operand order: base, scale, index, displacement/global, segment.
- `getAddressFromInstr()` reconstructs an `X86AddressMode` from an existing `MachineInstr` operand slice.
- Builder helpers include `addDirectMem`, `setDirectAddressInInstr`, `addOffset`, `addRegOffset`, `addRegReg`, `addFullAddress`, `addFrameReference`, and `addConstantPoolReference`.

Dependencies/integration:
- Depends on core codegen classes: `MachineInstr`, `MachineInstrBuilder`, `MachineOperand`, `MachineMemOperand`, `MachineFrameInfo`, `MachineFunction`, `MCInstrDesc`.
- `addFrameReference()` also creates and attaches a `MachineMemOperand`, making it relevant to alias analysis, stack object sizing, and memory effects.
- Used as a convenience layer during late backend instruction construction rather than during TableGen isel specification.

Risks:
- The operand order is fixed and easy to misuse; incorrect manual construction elsewhere would produce subtly invalid X86 addresses.
- `getAddressFromInstr()` only handles global-vs-immediate displacement in the visible code; other operand kinds would need care outside this snippet.
- `CP` exists in the struct but is not consumed in the shown helpers, so users need to understand whether constant-pool-related state lives elsewhere.

Study notes:
- The main invariant to remember is “every X86 memory operand is five machine operands.”
- `addFrameReference()` is the most semantically rich helper because it also synthesizes `MachineMemOperand` metadata.
- This file is a backend utility, not an instruction-definition file; it complements the `.td` files by making emitted `MachineInstr`s easier to build correctly.
