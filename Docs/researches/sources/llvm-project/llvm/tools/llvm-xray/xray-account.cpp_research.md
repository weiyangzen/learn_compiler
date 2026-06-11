# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-account.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-account.cpp`
Purpose: implements `llvm-xray account`, turning XRay trace records into per-function latency summaries.

Important symbols/configuration:
- CLI flags define input/output, `-keep-going`, `-recursive-calls-only`, `-deduce-sibling-calls`, `-format` (`text`/`csv`), sort field/order, `-top`, and `-instr_map`.
- `LatencyAccountant::accountRecord` is the core state machine over `ENTER`/`EXIT`/`TAIL_EXIT`.
- `RecursionStatus` packs recursion depth and a “has become recursive” bit into a `uint32_t` via `llvm::Bitfield`.
- `getStats` computes sum/min/max/median/90p/99p by mutating the timing vector with `std::nth_element`.
- `exportStatsAsText` and `exportStatsAsCSV` render final output.

Dependencies/integration:
- Depends on `xray-account.h`, `xray-registry.h`, `llvm/XRay/Trace.h`, `llvm/XRay/InstrumentationMap.h`, and `FuncIdConversionHelper` from the header.
- Registered through `CommandRegistration`; execution is dispatched by the shared xray command registry.
- Uses instrumentation maps for symbolization and file:line metadata.

Risks:
- Timestamp ordering is enforced globally through `CurrentMaxTSC`; out-of-order records fail even though min/max TSCs are still tracked.
- Sibling-call deduction is explicitly approximate and may over-attribute time.
- `SortField::FUNC` is declared but not implemented and hits `llvm_unreachable`.
- CSV output only quotes string fields; embedded quotes are not escaped here.

Study notes:
- Recursive-only mode does not change stack tracking, only whether completed calls are recorded.
- Error reporting prints the active per-thread stacks, which is useful for understanding broken traces.
