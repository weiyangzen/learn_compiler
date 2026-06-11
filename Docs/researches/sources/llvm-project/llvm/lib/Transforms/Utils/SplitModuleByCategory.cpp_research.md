# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SplitModuleByCategory.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SplitModuleByCategory.cpp`
Purpose: splits a module into multiple submodules based on caller-provided entry-point categories, pulling in each group’s transitive dependencies.

Important symbols/configuration:
- `EntryPointGroup` is a category id plus ordered `SetVector` of functions.
- `ModuleDesc` bundles a cloned module with its entry-point bookkeeping.
- `DependencyGraph` builds a reverse-style inclusion graph among `GlobalValue`s:
  - Any use by an instruction/global creates a dependency edge.
  - Indirect calls add edges from caller to all non-kernel functions of matching `FunctionType`.
- `collectFunctionsAndGlobalVariablesToExtract` seeds with entry points plus nondiscardable globals, then walks dependencies transitively.
- `extractSubModule` clones only requested definitions with `CloneModule`, then remaps entry-point pointers through `VMap`.
- `ModuleSplitter` iterates groups and emits one extracted submodule per group.
- `selectEntryPointGroups` uses `std::map<int, EntryPointSet>` for stable category ordering.

Dependencies:
- IR traversal utilities like `instructions(F)`.
- Cloning via `CloneModule`.
- Error-returning callback contract in `splitModuleTransitiveFromEntryPoints`.

Integration role:
- Higher-level, semantic module splitting API: category assignment is external, dependency closure is internal.

Risks:
- Indirect-call handling is conservative and can pull in every function with a matching signature.
- Dependency traversal treats constant-expression/global-variable use chains recursively; unusual user kinds hit `llvm_unreachable`.
- No deduplication across emitted modules; shared dependencies will be cloned into multiple outputs.

Study notes:
- The graph direction is “if node is present, these other globals must also be present.”
- Kernel calling convention is explicitly excluded from indirect-call candidate sets.
