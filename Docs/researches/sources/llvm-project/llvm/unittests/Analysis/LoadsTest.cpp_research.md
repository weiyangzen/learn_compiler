# Research: sources/llvm-project/llvm/unittests/Analysis/LoadsTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/LoadsTest.cpp`
Purpose: tests helper routines from `llvm/Analysis/Loads.h` for available-load forwarding, pointer replacement legality, and loop read-only classification.

Important symbols/configuration:
- `parseIR` parses test IR and prints errors tagged as `AnalysisTests`.
- `FindAvailableLoadedValue` is tested with same-base constant-offset stores and mixed address spaces.
- `canReplacePointersIfEqual` / `canReplacePointersInUseIfEqual` are tested across globals, GEPs, null pointers, different address spaces, `icmp`, and `ptrtoint`.
- `isReadOnlyLoop` is exercised with locally allocated memory vs external pointer input.

Dependencies:
- `Loads.h` plus analysis support from `AssumptionCache`, `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, and `DominatorTree`.
- Uses `DataLayout`-sensitive IR, especially for address-space/index-width behavior.

Integration role:
- Guards small but important utility logic used by optimization passes performing load forwarding, pointer reasoning, and loop memory classification.
- The tests show how these utilities behave without alias analysis (`nullptr` AA arguments).

Risks:
- Behavior is strongly dependent on `DataLayout` and provenance/address-space rules; backend or IR semantic shifts could change outcomes.
- `FindAvailableLoadedValueMixedAddrSpaceNullAA` documents a conservative `nullptr` result even when base objects are related through `addrspacecast`.

Study notes:
- Pointer replacement legality is context-sensitive: arbitrary equality is not enough outside special uses like `icmp`/`ptrtoint`.
- `isReadOnlyLoop` also reports non-dereferenceable loads via `NonDerefLoads`, not just a boolean classification.
