# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.h

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.h`
Purpose: declares a few convenience helpers for inspecting `Init`/`DagInit` shapes and the `insertStrRef` lifetime helper.

Important symbols/configuration:
- `isSpecificDef` checks whether an `Init` is a `DefInit` with a specific def name.
- `getDefOfSubClass` coerces a `DefInit` to `Record*` only if it is a subclass of a named class.
- `getDagWithSpecificOperator` and `getDagWithOperatorOfSubClass` do analogous checks for dag operators.
- `insertStrRef` is declared as a static-pool string copier.

Dependencies:
- Uses TableGen `Record.h` RTTI types and `StringRef`.

Integration role:
- Common parsing helpers for GlobalISel combiner backends working against heterogenous `Init`/dag payloads.

Risks:
- These helpers encode stringly-typed class/name checks; schema renames would silently break matching at compile time rather than through stronger typing.

Study notes:
- Useful as “shape probes” while reading larger matcher-import code elsewhere.
