# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/context/analysis.rs

## Purpose

This file performs the semantic and syntactic analysis that turns a completion cursor position into a `CompletionAnalysis`. It is the macro-aware classifier for the completion context: it maps the original file and a speculative file containing the completion marker through macro expansion, finds the effective token under the cursor, computes expected type/name hints, and classifies the location as a name definition, name reference, lifetime, string, cfg predicate, unexpanded attribute token tree, or macro segment.

## Important APIs and Data Structures

- `ExpansionResult` carries synchronized original/speculative syntax roots, original/speculative offsets, the inserted fake identifier token, and optional derive-specific context.
- `AnalysisResult<'db>` is the public-to-context result for this module. It contains `CompletionAnalysis<'db>`, expected type/name, `QualifierCtx`, the token in the expanded/original syntax, and original offset.
- `expand_and_analyze` is the entry point used by `CompletionContext::new`. It computes the fake identifier token, handles cursor-relative offsets within partially typed identifiers, invokes macro expansion, then calls `analyze`.
- `expand_maybe_stop` and `expand` recursively expand attribute macros, derive pseudo-expansions/helper expansions, and function-like macro calls while keeping the original and speculative trees synchronized.
- `analyze` validates token compatibility between original and expanded views, handles special derive completions, finds `ast::NameLike`, and dispatches classification.
- `expected_type_and_name` computes contextual expected type and optional expected name for ranking/rendering completions.
- `classify_lifetime`, `classify_name`, and `classify_name_ref` convert syntax parents and semantic facts into `LifetimeContext`, `NameContext`, and `NameRefContext`.
- Helper structures from `context` are heavily populated here: `PathCompletionCtx`, `PathExprCtx`, `PatternContext`, `QualifierCtx`, `AttrCtx`, `ParamContext`, `TypeLocation`, and `TypeAscriptionTarget`.

## Control Flow

The main flow starts in `expand_and_analyze`. The function identifies the right-biased fake identifier in the speculative file, normalizes the offset to the start of that identifier, then calls `expand_maybe_stop`. If macro expansion cannot proceed and the original cursor is not inside a macro call, it falls back to the unexpanded syntax roots.

`expand` first tries attribute macro expansion by walking paired ancestor items from the original and speculative files. It then handles token trees and attribute metadata for derive completions, including pseudo derive expansion and derive helper expansion. If those do not apply, it expands function-like macro calls after checking that the original and speculative macro paths match. Each expansion maps fake tokens containing `COMPLETION_MARKER`, compensates offsets for inserted marker text, recursively attempts further expansion, and chooses the lowest-ranked mapped token.

`analyze` consumes the expansion result. It rejects incompatible token-kind mappings except for punctuation/trivia and identifier-family equivalences. Derive pseudo-expansion has a special path: it classifies the mapped name reference and rewrites its `PathKind` to `PathKind::Derive` with existing derives resolved from the original attribute. Non-name locations are classified as string completion, unexpanded attribute input, macro segment, or cfg predicate. Name-like locations are routed to lifetime, name-definition, or name-reference classifiers and paired with expected type/name data.

`expected_type_and_name` walks outward from a token with special biasing for trivia after assignment, return, break, continue, and lifetime labels. It recognizes let statements, let expressions, assignment/logical binary expressions, active function parameters, record fields, match arms and bodies, if expressions, identifier and tuple-struct patterns, functions and returns, break expressions, closures, closure parameter lists, enum variants, and statement/item fallbacks. Reference and dereference prefixes are folded into the expected type by stripping or adding shared references.

`classify_name_ref` is the largest classifier. It handles record expression/pattern fields, field and method access, extern crate references, path contexts, macro calls, attributes, visibility paths, use trees, patterns, type positions, item positions, qualifier resolution, and leading qualifier tokens such as `unsafe`, `async`, `safe`, visibility, and ABI fragments. It also rejects some parser-recovery positions such as incomplete `for pat $0` where only `in` should be completed.

## Dependencies

The file depends on `hir` for semantic information, macro expansion, types, enum variants, and semantic ancestors. It uses `ide_db` for `RootDatabase`, active parameter detection, and loop discovery. It uses `syntax` AST/token APIs extensively, including `AstNode`, `AstToken`, token navigation, `match_ast!`, `TextRange`, `TextSize`, and generated AST node types. `itertools` supplies `Either`, `Itertools`, and collection helpers. Internal dependencies are the completion context model and postfix helpers `is_in_condition` and `is_in_value`.

## Integration Points

`CompletionContext::new` is the expected upstream caller of `expand_and_analyze`. The returned `CompletionAnalysis` selects the completion routine in `lib.rs`. Expected type/name and `QualifierCtx` influence downstream ranking, snippet behavior, keyword completion, path completion, and render decisions. The macro expansion path integrates with HIR speculative expansion APIs and is particularly important for completions inside macro arguments, attribute inputs, derive lists, and derive helper token trees.

## Risks

The file relies on careful offset compensation between original and speculative syntax; comments note that proc macros can duplicate or rewrite marker text in ways the heuristic cannot fully model. Recursive macro expansion must stop when original and speculative states diverge, so some valid macro positions may produce no analysis. Many branches depend on parser recovery shapes around incomplete code, making them sensitive to syntax grammar changes. Helper functions with `_compensated` are explicitly wrong for nodes before the fake identifier, so using the wrong locator can misclassify contexts. Expected-type inference intentionally avoids some cases, such as bare parameter pattern recovery, and comments/FIXMEs call out incomplete support for `cfg_attr`, HIR-based generic parameter matching under cfg, and speculative database forking.

## Test and Build Signals

Coverage markers in this file are exercised by `context/tests.rs` expected-type tests. The companion test file checks let bindings, function parameters, references/dereferences, record fields, match arms, if/let, closures, generic calls, functional update, assignments, returns, breaks, and logical operators. Build signals include successful type-checking against `hir`, `ide_db`, and `syntax` APIs, plus downstream completion behavior through `CompletionContext::new` and `completions` in `lib.rs`. Additional focused tests would be valuable for macro expansion branches, derive helper completion, qualifier recovery, and path-kind classification around parser recovery.
