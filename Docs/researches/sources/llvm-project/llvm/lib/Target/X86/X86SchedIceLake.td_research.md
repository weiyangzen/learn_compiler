# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedIceLake.td

Source group: `group-006629-29def5a5d945`
Grouped report: `Docs/researches/groups/group-006629-29def5a5d945_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedIceLake.td`
Purpose: Ice Lake scheduling model for LLVM X86. The header explicitly says it is mainly copied from `X86SchedSkylakeServer.td` and intended for iterative refinement toward Sunny/Cypress Cove modeling, so this file is both an active model and a transitional fork.

- `IceLakeModel` is materially newer/wider: `IssueWidth = 6`, `MicroOpBufferSize = 352`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Resource model expands to 10 ports: execution on `ICXPort0/1/5/6`, loads/address on `ICXPort2/3`, store addresses on `ICXPort7/8`, store data on `ICXPort4/9`. Group resources like `ICXPort49`, `ICXPort78`, `ICXPort0156` encode this topology.
- `ICXPortAny` still uses `BufferSize = 60`, but now spans all 10 ports; `ICXDivider` and `ICXFPDivider` model divide resources.
- `ICXWriteResPair` keeps the same register/folded-load abstraction pattern as Haswell/Broadwell, but mappings reflect Ice Lake’s widened machine and AVX-512-era instruction set.
- The file covers generic integer/fp/vector writes plus a large AVX-512 mask/gather/scatter/conflict-detection surface through many `InstRW` groups such as `K*`, `VPCONFLICT*`, `VEXPAND*`, `VCOMPRESS*`, EVEX gathers/scatters, and ZMM-specific zero-idioms.
- Integration role is broader than older models: besides classic X86 scheduling classes, it maps many EVEX/ZMM instruction spellings directly via regex-heavy `InstRW` groups, suggesting this file is a major scheduling source for AVX-512-capable Intel targets.
- Zero-idiom handling is extended for XMM/YMM/ZMM forms: `ICXWriteFZeroIdiom{,Y,Z}`, `ICXWriteVZeroIdiomLogic{X,Y,Z}`, `ICXWriteVZeroIdiomPSUB`, and `IsZeroIdiomFunction` include EVEX spellings like `VXORPSZrr`, `VPXORDZrr`, and `VPSUB*Z*`.
- CMOV/SETCC special cases remain, but on Ice Lake they cost fewer resources than Haswell/Broadwell because the base `WriteCMOV`/`WriteSETCC` model is leaner.
- Visible dependency issue: `WriteIMulHLd` adds `SkylakeServerModel.LoadLatency` instead of `IceLakeModel.LoadLatency`. If intentional, it is opaque here; if accidental, it is a copy/paste hazard.
- Other risks are explicit in the header: the model is acknowledged as a copy needing iterative improvement. The file is also extremely long, hand-tuned, and regex-driven, which raises maintenance and verification cost, especially for EVEX gather/scatter/conflict groups.
- Study notes: start with the architectural deltas from Haswell/Broadwell (6-wide decode, 10 ports, separate store-address/store-data resources), then study `ICXWriteResPair`, then the AVX-512-specific `InstRW` groups. The most important conceptual shift is that this file is not just a latency table; it is a dense port-pressure model for modern vector and mask instructions.
