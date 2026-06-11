# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SymbolRewriter.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SymbolRewriter.cpp`
Purpose: implements a symbol-renaming pass driven by YAML map files, supporting functions, globals, and aliases.

Important symbols/configuration:
- Hidden CLI list `RewriteMapFiles("rewrite-map-file", ...)` supplies YAML inputs.
- `rewriteComdat` keeps comdat names synchronized with renamed `GlobalObject`s.
- `ExplicitRewriteDescriptor` rewrites one exact symbol from `Source` to `Target`; optional `Naked` prefixes function names with `\01`.
- `PatternRewriteDescriptor` applies regex substitution over all symbols of a kind.
- Type aliases define concrete descriptor classes for functions, globals, and named aliases.
- `RewriteMapParser`:
  - loads buffers from files,
  - parses YAML documents as mappings,
  - dispatches by top-level keys `"function"`, `"global variable"`, `"global alias"`,
  - validates that exactly one of `target` or `transform` is present,
  - validates regex syntax for pattern-based rewrites.
- `RewriteSymbolPass::runImpl` applies all descriptors; `loadAndParseMapFiles` populates them from CLI files.

Dependencies:
- YAML streaming parser APIs.
- `Regex` substitution.
- Module symbol lookup methods (`getFunction`, `getGlobalVariable`, `getNamedAlias`).

Integration role:
- Compiler pass for mass symbol rewriting without manually editing IR/module text.

Risks:
- `report_fatal_error` is used for unreadable files, invalid transforms, and parse failures; bad input is fatal.
- Pattern rewrites iterate live module symbol lists and may collide with existing names; code resolves this by adopting existing `ValueName`s when target already exists.
- Comments document a YAML grammar, but parser is case-sensitive on keys like `"source"`, `"target"`, `"transform"`, `"naked"`.

Study notes:
- Separate “descriptor definition” from “parser”; the parser only builds rewrite actions, and `performOnModule` executes them.
- Comdat rewriting matters for ABI/linkage correctness when renaming global objects.
