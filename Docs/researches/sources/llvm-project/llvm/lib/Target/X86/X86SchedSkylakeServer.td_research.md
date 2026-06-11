# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeServer.td

Source group: `group-006632-a467f4c809e7`
Grouped report: `Docs/researches/groups/group-006632-a467f4c809e7_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeServer.td`
Purpose: concrete TableGen machine model for Skylake server cores. It follows the same overall structure as the client model, but extends scheduling coverage for AVX-512/EVEX instructions, mask registers, gathers/scatters, and ZMM-width operations.

Important symbols/configuration:
- `SkylakeServerModel : SchedMachineModel` uses the same visible top-level machine constants as client: `IssueWidth = 6`, `MicroOpBufferSize = 224`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Ports/resources mirror the client model with `SKXPort0`..`SKXPort7`, plus grouped resources like `SKXPort23`, `SKXPort015`, `SKXPort0156`.
- `SKXPortAny` and `SKXRCU` model the unified scheduler and retire unit.
- `ReadAdvance` bindings are the same visible load/bypass setup as client.
- `multiclass SKXWriteResPair` is the server analogue of the client helper, emitting register and folded-load write resources.
- Unlike the client file, many `Write*Z` forms are implemented rather than unsupported: `WriteFMoveZ`, `WriteFAddZ`, `WriteVecALUZ`, `WriteVecMoveZ`, `WriteCvt*Z`, `WriteFDivZ`, `WriteFSqrtZ`, etc.
- AVX-512-specific scheduling appears throughout `InstRW` groups: `K*` mask ops, EVEX gather/scatter (`SKXWriteGatherEVEX*`, `VSCATTER*`, `VPGATHER*`), conflict detection (`VPCONFLICT*`), compress/expand, mask moves, and ZMM-width conversions.
- Zero-idiom handling is extended to ZMM/EVEX forms via `SKXWriteFZeroIdiomZ`, `SKXWriteVZeroIdiomLogicZ`, and larger `IsZeroIdiomFunction` coverage.
- Predicate-based CMOV/SETCC special cases remain, using `SKXCMOVA_CMOVBErr` and `SKXSETA_SETBErr`.

Dependencies:
- Builds on the abstract `Write*`/`Read*` definitions from `X86Schedule.td`.
- Uses the same TableGen scheduling primitives as the client file.
- Depends on X86 instruction records for both legacy/SSE/AVX and EVEX/AVX-512 opcode families.

Integration role:
- Server-Skylake scheduling backend plugged in via `let SchedModel = SkylakeServerModel in { ... }`.
- Supplies a richer concrete model than the client version, especially for 512-bit/vector-mask instructions and scattered memory ops.
- It is the visible bridge from generic X86 scheduling abstractions to SKX-specific latency/uop/resource behavior.

Risks:
- `CompleteModel = 0` again permits silent fallback for unmapped opcodes.
- The file contains visible approximations and TODO-like caveats, e.g. comments around divider usage and `WritePSADBWZ` saying 512-bit ops likely need stricter port joining than modeled.
- Some timings are annotated as rough ranges in comments rather than exact derivations.
- The file is very large and regex-heavy; maintenance risk is high because opcode-family coverage is easy to drift out of sync with instruction definitions.

Study notes:
- The fastest way to understand the delta from client is to scan for implemented `*Z` resources and EVEX-only `InstRW` groups.
- `SKXWriteGatherEVEX*` and `VSCATTER*` groups are the clearest examples of server-only modeling breadth.
- Mask register ops (`KAND*`, `KMOV*`, `KTEST*`, `KORTEST*`) are first-class citizens here, which is a good signal that this file is the AVX-512-capable counterpart.
- The structure still mirrors the client file closely, so side-by-side comparison is practical when studying differences.
