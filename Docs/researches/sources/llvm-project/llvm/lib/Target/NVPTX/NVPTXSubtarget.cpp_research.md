# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.cpp`
Purpose: implements NVPTX subtarget initialization, PTX-version validation against SM targets, and feature-query helpers.

Key symbols/configuration: hidden opts `nvptx-no-f16-math`, `nvptx-no-f32x2`; helpers `SM/SMF/SMA`; `getMinPTXVersionForSM`; `initializeSubtargetDependencies`; feature predicates like `hasPTXWithFamilySMs`, `hasPTXWithAccelSMs`, `allowFP16Math`, `hasF32x2Instructions`, `hasNativeBF16Support`, `failIfClustersUnsupported`.

Dependencies/integration: builds on generated subtarget info, owns `NVPTXSelectionDAGInfo`, and is embedded in `NVPTXTargetMachine`.

Risks: the SM-to-min-PTX mapping is manually curated and must stay in sync with PTX ISA release history. Unknown SM versions call `llvm_unreachable`, so generated feature tables must remain consistent.

Study notes: `FullSmVersion` encodes base/family/accelerated variants and is central to new architecture-family feature gating.
