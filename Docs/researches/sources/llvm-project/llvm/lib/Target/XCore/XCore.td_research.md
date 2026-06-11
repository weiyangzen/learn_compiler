# Research: sources/llvm-project/llvm/lib/Target/XCore/XCore.td

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCore.td`
Top-level TableGen description for the XCore target.

It includes register, instruction, and calling-convention descriptions; remaps pseudo pointer operands for `GRRegs`; defines `XCoreInstrInfo`; declares two processors (`generic`, `xs1b-generic`) with no itineraries; and defines `Target XCore` with `InstructionSet = XCoreInstrInfo`.

Integration role: root input for all generated XCore `.inc` files used across codegen/MC/disassembly. Risk/study note: subtarget modeling is intentionally light here; there are no itinerary-based scheduling descriptions in this file.
