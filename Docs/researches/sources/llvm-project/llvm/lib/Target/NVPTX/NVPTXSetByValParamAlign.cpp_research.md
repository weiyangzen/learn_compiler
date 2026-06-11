# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSetByValParamAlign.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSetByValParamAlign.cpp`
Purpose: raises explicit alignment on byval parameters and propagates improved alignment to reachable loads at constant offsets, enabling better vectorized param accesses and better IR reasoning.

Key symbols/configuration: `setByValParamAlign`, `propagateAlignmentToLoads`, `setByValParamAlignment`, legacy/new-PM pass wrappers. Alignment policy delegates to `getFunctionParamOptimizedAlign`.

Dependencies/integration: depends on `NVPTXUtilities`, `DataLayout`, and load-use graph walking through `bitcast`, `addrspacecast`, and constant-offset `GEP`. Scheduled before `NVPTXLowerArgs`.

Risks: propagation only handles constant-offset reachability and only updates loads, not stores. Pass returns changed for every byval arg even if the attribute already matched, because load propagation still runs.

Study notes: this is mostly an IR metadata/attribute precision pass, but it is important because later alignment-aware transforms otherwise assume overly weak alignment.
