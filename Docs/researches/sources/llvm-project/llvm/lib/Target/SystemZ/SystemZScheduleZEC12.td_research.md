# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZEC12.td

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZEC12.td`
Purpose: Scheduling model for zEC12, sitting between z196 and newer z13+/z17 models.

Important symbols/configuration: `ZEC12Model` uses `IssueWidth = 3`, `MicroOpBufferSize = 40`, `MispredictPenalty = 16`, and `UnsupportedFeatures = Arch10UnsupportedFeatures.List`. Resource set extends z196 with `ZEC12_VBUnit` and `WriteRes<VBU>`, allowing branches/traps/NOP hints to avoid overloading LSU scheduling. Other resources are `FXU`, `LSU`, `FPU`, `DFU`, and `MCD`. It includes transactional execution (`TBEGIN`, `TEND`, `TABORT`, `ETND`, `NTSTG`) and processor-assist scheduling not present in z196’s visible subset.

Dependencies/integration: Same TableGen scheduler machinery; regex mappings feed generated schedule classes consumed by the SystemZ backend.

Risks: Like z196, the model relies on large mnemonic regex blocks and approximate long-latency placeholders. The added branch unit improves fidelity, but the file still duplicates substantial content from neighboring CPU models, so consistency bugs are plausible. Special cases such as `TR`, `TBEGIN`, and system instructions are modeled with coarse buckets rather than detailed microarchitectural behavior.

Study notes: zEC12 is useful as a transition point: it introduces explicit branch scheduling and transactional-execution coverage while still using the older `FXU`/`FPU`/`DFU` resource style rather than z17’s more granular split.
