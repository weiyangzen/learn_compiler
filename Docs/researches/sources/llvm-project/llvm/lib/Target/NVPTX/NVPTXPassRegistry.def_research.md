# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPassRegistry.def

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPassRegistry.def`
Purpose: declarative registry of NVPTX passes for pass-builder integration.

Key symbols/configuration: macro-driven entries for module passes (`generic-to-nvvm`, `nvptx-lower-ctor-dtor`, `nvvm-reflect`), function analyses (`nvptx-aa`), and function passes such as `nvptx-copy-byval-args`, `nvptx-lower-args`, `nvptx-mark-kernel-ptrs-global`, `nvptx-tag-invariant-loads`, `nvptx-ir-peephole`.

Dependencies/integration: included by `TargetPassRegistry.inc` machinery in `NVPTXTargetMachine::registerPassBuilderCallbacks`.

Risks: ordering here affects pipeline availability, not scheduling. Macro name conventions must match the consumer include site.

Study notes: this file is the new-PM registration index, distinct from legacy `initialize...Pass` registration in `LLVMInitializeNVPTXTarget()`.
