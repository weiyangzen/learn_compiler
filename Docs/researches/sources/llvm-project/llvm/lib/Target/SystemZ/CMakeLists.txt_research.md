# Research: sources/llvm-project/llvm/lib/Target/SystemZ/CMakeLists.txt

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/CMakeLists.txt`
Purpose: top-level build script for the SystemZ target.

Important symbols/configuration: declares the `SystemZ` component group with JIT, sets `LLVM_TARGET_DEFINITIONS`, generates all major TableGen outputs, builds `SystemZCodeGen` from a long source list, links analysis/codegen/MC/target parser/etc., and adds `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirectories.

Dependencies/integration: this is the build graph root for SystemZ codegen and MC support.

Risks: build-only, but it reveals which generated artifacts and subsystems exist in the target.

Study notes: good orientation file for SystemZ backend scope and generated outputs.
