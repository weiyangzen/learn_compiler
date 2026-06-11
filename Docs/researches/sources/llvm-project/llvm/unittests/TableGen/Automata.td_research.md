# Research: sources/llvm-project/llvm/unittests/TableGen/Automata.td

Source group: `group-007263-7a76afcf60eb`
Grouped report: `Docs/researches/groups/group-007263-7a76afcf60eb_research.md`

## `sources/llvm-project/llvm/unittests/TableGen/Automata.td`
- Purpose and integration: TableGen source that defines test enums and automata used to generate `AutomataTables.inc` and `AutomataAutomata.inc` for the TableGen unit tests.
- Important symbols and configuration: `SymKind` and `BinRequirementKindEnum` are `GenericEnum`s; `SimpleAutomaton`, `TupleAutomaton`, `NfaAutomaton`, and `BinPackerAutomaton` are `GenericAutomaton`s over custom `Transition` subclasses; `multiclass BinAssignments`/`DblBinAssignments` use list fields as a conditional-instantiation hack.
- Risks and study notes: state encoding is compact bitfield-based and type remapping is explicit through `TypeOf_*` overrides; the bin-packer model is the densest part and worth reading together with `AutomataTest.cpp` because test expectations assume exact bit layout and NFA path enumeration.
