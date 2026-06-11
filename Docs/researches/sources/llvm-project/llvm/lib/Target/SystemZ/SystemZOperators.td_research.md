# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperators.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperators.td`

- Purpose: declares SystemZ SelectionDAG surface area for TableGen: type profiles (`SDT_*`), target/custom DAG nodes (`z_*`), and reusable pattern fragments (`PatFrag`, `PatFrags`, helper classes) used by instruction selection.
- Important symbols/configuration: `SDT_Z*` profiles encode operand/result shapes for calls, comparisons, atomics, string ops, vector ops, and transactional execution; node defs map either LLVM generic opcodes (`ISD::*`) or `SystemZISD::*` to typed DAG nodes; `let IsStrictFP = true` blocks provide strict-FP scalar/vector variants.
- Dependencies: relies on LLVM TableGen DAG typing/pattern machinery, generic `ISD` nodes, target enum names such as `SystemZISD::CALL`, condition-code glue operand `CC`, and helper C++ predicates referenced inside `PatFrag` bodies like `storeLoadIsAligned`, `getLoadExtType`, `storeLoadCanUseMVC`, `shouldSelectForReassoc`.
- Integration role: this is the semantic bridge between IR/legalized DAGs and concrete SystemZ instructions. Later `.td` pattern files match against these fragments, while backend C++ lowering code must emit the exact node names and operand conventions defined here.
- Risks: many nodes depend on precise operand ordering and implicit CC/glue conventions (`z_br_ccmask_1`, `z_select_ccmask_1`, carry/overflow nodes, atomic wrappers). Small type-profile mistakes can silently break pattern matching or produce invalid legalization paths, especially for untyped `GR128`/`i128`, strict-FP chaining, and vector element index widths fixed to `i32`.
- Study notes: read in three passes: scalar control-flow/call nodes, memory/atomic/string nodes, then vector nodes/fragments. The fragment classes near the end are especially important because they encode canonical DAG shapes the rest of the backend expects, including MVC/block-op peepholes, sign/zero-extension variants, and vector load/store insertion forms.
