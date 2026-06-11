# Research: sources/llvm-project/llvm/utils/TableGen/SDNodeInfoEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/SDNodeInfoEmitter.cpp`
- Purpose: `-gen-sd-node-info` backend that emits target SDNode enum values and compact `SDNodeInfo` descriptor tables.
- Important symbols/configuration: CLI options `sdnode-namespace` and `warn-on-skipped-nodes`; `NodesByName` groups nodes by enum suffix; `haveCompatibleDescriptions()` filters groups; `emitEnum()`, `emitNodeNames()`, `emitTypeConstraints()`, `emitDescs()`.
- Dependencies: `CodeGenDAGPatterns` for `SDNodeInfo`, `CodeGenTarget`, `StringToOffsetTable`, `SequenceToOffsetTable`.
- Integration role: emits `GET_SDNODE_ENUM` and `GET_SDNODE_DESC` fragments, including node-name strings, `VTByHwMode` data, `SDTypeConstraint` pools, `SDNodeDesc[]`, and a static `SDNodeInfo` instance.
- Risks: nodes with the same enum name but incompatible prototypes/selected flags are dropped entirely; nodes with differing type constraints are kept but emitted as unconstrained; malformed namespace-qualified enum names are skipped.
- Study notes: compatibility intentionally ignores non-constraint properties like associative/commutative flags; constraint sequences are reversed before pooling to improve suffix-sharing in `SequenceToOffsetTable`.
