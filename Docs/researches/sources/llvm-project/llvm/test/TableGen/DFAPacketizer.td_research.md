# Research: sources/llvm-project/llvm/test/TableGen/DFAPacketizer.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DFAPacketizer.td`
Purpose: tests DFA packetizer resource-index mapping across processor itinerary models. Key symbols are functional units `FU0/FU1`, itinerary classes `OP0/OP1`, itinerary list `Itin`, and both `ProcessorModel` and old-style `Processor` records. Role: ensures generated packetizer code can translate `ProcID` to the right resource table index. Study note: this is about model plumbing, not packetization legality itself.
