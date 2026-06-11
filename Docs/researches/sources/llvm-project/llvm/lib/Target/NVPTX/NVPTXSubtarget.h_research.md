# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSubtarget.h`
Purpose: declares the NVPTX subtarget object and a large matrix of capability queries used across lowering, instruction selection, and validation.

Key symbols/configuration: stored state `TargetName`, `PTXVersion`, `FullSmVersion`, `SmVersion`, `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`; many boolean feature probes such as `hasAtomCas16`, `hasClusters`, `hasTcgen05InstSupport`, `hasFP8ConversionSupport`, `hasCvtaParam`, `hasPTXASUnreachableBug`.

Dependencies/integration: consumed broadly by TTI, target machine, lowering passes, and instruction selection; includes generated subtarget header.

Risks: feature predicates encode backend policy and PTX/SM compatibility knowledge directly in C++; maintenance burden is high as NVIDIA target families evolve.

Study notes: this header is the backend’s capability contract. Many higher-level decisions reduce to these helpers.
