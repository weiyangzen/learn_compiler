# Research: sources/rust/compiler/rustc_expand/src/expand.rs

## Purpose

`expand.rs` is the macro expansion engine. It defines AST fragment kinds, collects macro invocations from AST nodes, replaces them with placeholders, resolves and expands invocations, recursively expands generated output, handles cfg/cfg_attr during collection, parses token-based macro output, loads out-of-line modules, assigns node ids in monotonic mode, and finally splices expanded fragments back into the AST.

## Important APIs/Data Structures

- `AstFragment` and `AstFragmentKind` represent all expansion result positions, including expressions, types, statements, items, assoc items, foreign items, arms, fields, generic params, where predicates, and whole crates.
- `SupportsMacroExpansion` records whether a fragment kind supports expansion and whether inner attributes are supported.
- `Invocation` stores an `InvocationKind`, expected fragment kind, and `ExpansionData`.
- `InvocationKind` covers bang macros, attribute macros, derives, and glob delegation macros.
- `MacroExpander<'a, 'b>` is the main driver. Key methods are `expand_crate()`, `fully_expand_fragment()`, `collect_invocations()`, `expand_invoc()`, and `parse_ast_fragment()`.
- Free `parse_ast_fragment()` maps an `AstFragmentKind` to parser entry points.
- `ensure_complete_parse()` reports token leftovers after parsing a macro expansion.
- `InvocationCollectorNode` abstracts per-AST-node collection behavior for attributes, macro calls, cfg stripping, delegation, flattening, and target classification.
- `InvocationCollector` implements `MutVisitor` to traverse the AST, process cfg/cfg_attr, collect invocations, and replace them with placeholders.
- `ExpansionConfig` stores crate name, features, recursion limit, trace-macro flag, test stripping, span debug, and proc-macro backtrace settings.

## Control Flow

`expand_crate()` initializes the root module path from the crate source file and calls `fully_expand_fragment()` on the crate fragment. `fully_expand_fragment()` saves current context, collects initial invocations, resolves imports, and then repeatedly resolves and expands pending invocations.

Collection is performed by `collect_invocations()`. It first asks resolver to resolve `$crate` references for pretty-printing, runs `InvocationCollector` over the fragment, adds any extra derive placeholders, and in monotonic mode sends the placeholder-containing fragment to resolver for reduced-graph construction. Incremental builds also stamp invocation spans with parent definitions.

The expansion loop pops invocations, resolves unknown macro paths via `ResolverExpand::resolve_macro_invocation()`, and retries indeterminate invocations until progress stops. When stuck, non-monotonic expansion enters force mode; monotonic expansion treats force mode without errors as a delayed bug. Successful expansion output is recursively collected before being stored by expansion depth. Derive resolutions returned from resolver are converted into queued derive invocations with their own placeholders.

`expand_invoc()` enforces recursion limits, dispatches by invocation kind and extension kind, gates proc-macro hygiene cases, invokes token-based or legacy expanders, parses token output to the expected `AstFragmentKind`, records macro stats when enabled, and returns dummy fragments on guaranteed errors. Attribute expansion removes the active attribute and later reinserts inert attributes. Derive expansion can use legacy derive, token-style derive, or macro_rules derive support. Glob delegation expands suffixes into single delegation items.

After all invocations are expanded, `PlaceholderExpander` receives expanded fragments keyed by placeholder node ids. The original placeholder-containing fragment is visited and placeholders are replaced with their expanded output.

## Dependencies

The file depends on `rustc_ast` mutation and visit traits, parser entry points, attribute parsing/evaluation, feature gates, session/lint infrastructure, span hygiene, `smallvec`, and local modules `base`, `config`, `errors`, `mbe::diagnostics`, `module`, `placeholders`, and `stats`.

## Integration Points

- `base.rs` supplies `ExtCtxt`, `SyntaxExtensionKind`, `MacResult`, resolver hooks, module data, and expansion data.
- `config.rs` supplies `StripUnconfigured` and cfg trace conversion used during collection.
- `module.rs` is called when item collection encounters inline or out-of-line modules.
- Resolver integration is central: imports, macro resolution, derive resolution, placeholder graph visitation, node id generation, stripped cfg item recording, glob delegation registration, and impl-trait names all flow through `ResolverExpand`.
- `mbe::diagnostics::annotate_err_with_kind()` improves parse errors for macro output.
- `placeholders` supplies dummy AST fragments and later splicing.
- `stats` records macro expansion statistics under `-Zmacro-stats`.

## Risks

- Expansion order is subtle: placeholders are collected before resolution, derive-generated invocations are ordered before collected output invocations, and retries depend on progress. Small ordering changes can affect name resolution and diagnostics.
- Force mode is recovery-oriented and must not hide real resolver bugs, especially in monotonic mode.
- AST fragment kind mismatches can produce dummy recovery nodes; downstream phases must not assume expansion output was semantically valid after an error.
- Cfg stripping is interleaved with collection. Incorrect target classification or cfg trace insertion can affect linting, resolver stripped-item tracking, or proc-macro input.
- Out-of-line module loading mutates module state and can request reconfiguration when inner attributes are added.
- Attribute macros may need fake token streams when original tokens are unavailable; token loss can change proc-macro behavior.
- Recursion-limit reduction reuses the first guaranteed error to avoid repeated diagnostics; changes here affect error recovery shape.

## Test/Build Signals

- UI tests for macro expansion order, derive helper attributes, cfg/cfg_attr stripping, recursive macros, wrong-fragment errors, incomplete parse diagnostics, proc-macro hygiene gates, and trace macros are primary.
- Incremental tests should cover parent-def span stamping and placeholder graph visitation.
- Module tests with out-of-line modules, recursive modules, and inner attributes validate module integration.
- Glob delegation tests should cover list expansion, empty delegation errors, traitless qualified paths, and outside-impl errors.
- `-Zmacro-stats` tests or manual compiler runs can validate stats paths without changing expansion output.
