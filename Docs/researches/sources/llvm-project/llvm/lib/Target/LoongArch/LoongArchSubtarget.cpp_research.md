# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.cpp`
Purpose: initializes per-subtarget feature state, ABI choice, processor defaults, and SelectionDAG support objects.
Important symbols/configuration: hidden CLI `loongarch-use-aa`; `initializeSubtargetDependencies` chooses default CPUs (`generic-la32`/`generic-la64`), parses features, validates LA32/LA64 consistency against triple, sets `GRLen`/`GRLenVT`, and computes ABI; `initializeProperties` sets default function/loop alignment and max alignment bytes.
Dependencies: generated subtarget info, `LoongArchABI::computeTargetABI`, `LoongArchFrameLowering`, `LoongArchTargetLowering`, `LoongArchSelectionDAGInfo`.
Integration role: this is the construction-time hub for backend configuration, feeding later instruction selection, frame lowering, TTI, and pass heuristics.
Risks: triple/feature mismatches are fatal. Alignment defaults are hard-coded to LA464-inspired values, so performance tuning for other cores is intentionally deferred.
Study notes: the subtarget owns several target-policy defaults that are not in TableGen yet, especially alignment and alias-analysis enablement.
