# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/IPC/A55-8-ldr.s

Source group: `group-007029-4d65105c6b70`
Grouped report: `Docs/researches/groups/group-007029-4d65105c6b70_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/IPC/A55-8-ldr.s`
- Purpose: documents another known A55 modeling gap involving address generation and load forwarding.
- Important symbols/configuration: marked `XFAIL: *`; only checks `IPC: 1.50`. Comments cite two missing model features: skewed ALU support and forwarding from ALU to LD/ST pipeline.
- Dependencies: `llvm-mca` and `FileCheck`, but intentionally failing until the model improves.
- Integration role: records expected hardware behavior for an address-dependent load sequence: `add`, `and`, indexed `ldr`.
- Risks: as with other XFAILs, useful documentation but weak regression protection.
- Study notes: the indexed load `ldr w14, [x10, w12, uxtw #2]` is the key consumer of unmodeled address-generation behavior.
