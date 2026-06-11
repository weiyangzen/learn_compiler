# Research: sources/llvm-project/llvm/tools/lli/ForwardingMemoryManager.h

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/lli/ForwardingMemoryManager.h`
Bridges legacy MCJIT interfaces to ORC remote execution helpers. `ForwardingMemoryManager` forwards `RTDyldMemoryManager` allocation/finalization/symbol queries to a pluggable remote `RuntimeDyld::MemoryManager` plus `LegacyJITSymbolResolver`, while `RemoteResolver` uses `EPCGenericDylibManager` to resolve symbols in the executor process. Integration role is remote MCJIT support inside `lli`; study note: symbol lookup is only implemented for direct lookup, with `findSymbolInLogicalDylib` returning `nullptr`, and pointer provenance/ownership assumptions are entirely delegated to the remote EPC layer.
