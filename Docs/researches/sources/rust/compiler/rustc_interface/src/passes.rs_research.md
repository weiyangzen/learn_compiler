# Research: sources/rust/compiler/rustc_interface/src/passes.rs

## Purpose

This file drives the high-level `rustc_interface` compilation passes: parsing crate input, running pre-expansion and early linting, configuring and expanding macros, resolving names, wiring default query providers, creating the global type context, running required semantic analyses, starting codegen, and deriving crate naming/type/output behavior. It is the central bridge between session/options state, AST/HIR lowering, query system setup, lint infrastructure, metadata, incremental compilation, and backend code generation.

## Important APIs/Data Structures

- `parse(sess) -> ast::Crate` constructs a parser from `Session` input, parses the crate module, emits parse errors fatally, and injects command-line crate attributes.
- `configure_and_expand(krate, pre_configured_attrs, resolver) -> ast::Crate` performs pre-expansion linting, standard-library/prelude injection, macro expansion, test/proc-macro harness injection, AST validation, crate-type validation, and final name resolution.
- `DEFAULT_QUERY_PROVIDERS: LazyLock<Providers>` registers query implementations for analysis, HIR lowering, resolver outputs, early linting, env-var tracking, limits, proc-macro declarations, and providers from many compiler crates.
- `create_and_enter_global_ctxt` computes preconfigured attributes, crate name/types, stable crate id, output filenames, dep graph, arenas, providers, and feeds initial queries before entering a `TyCtxt`.
- `run_required_analyses` forces guaranteed analyses such as HIR validation, entry point, proc-macro declarations, limits, delayed lints, type/HIR analysis, borrow checking, layout, ABI tests, and liveness.
- `analysis` layers privacy, deathness, lint checking, extern declaration checks, lint expectation checks, diagnostic item loading, and optional final MIR validation on top of required analyses.
- `start_codegen` writes metadata, invokes or skips the backend, emits type-size stats, and packages `CrateInfo`.
- `get_crate_name`, `parse_crate_name`, `collect_crate_types`, `write_dep_info`, and `write_interface` implement important externally visible compiler behaviors.

## Control Flow

The normal flow begins with `parse`, then `create_and_enter_global_ctxt` preconfigures attributes and feeds `crate_for_resolver`, `features_query`, `crate_name`, and `output_filenames` into the global context. The resolver query `resolver_for_lowering_raw` steals the parsed crate, constructs a `Resolver`, calls `configure_and_expand`, freezes the crate store, and returns resolver state plus expanded AST for lowering.

`configure_and_expand` first lints the pre-expanded crate and registers built-in macros, then injects standard-library imports, expands macros inside an `ExtCtxt`, drains buffered lints, checks unused macros, optionally prints macro stats, injects the test harness, runs AST validation, validates crate-type combinations, injects proc-macro harnesses, and calls `resolver.resolve_crate`.

Later, the `analysis` query calls `run_required_analyses`, aborts on non-lint errors, then runs parallel module privacy/deathness/lint/extern checks and final MIR validation when requested. Codegen starts through `start_codegen`, which checks delayed bugs/errors, writes metadata, either calls `codegen_backend.codegen_crate` or returns empty `CompiledModules`, and builds `CrateInfo`.

Dep-info writing forces resolver/lowering side effects first, builds all output paths, prevents overwriting input files or colliding with directories, creates temp/output directories, and writes Makefile-compatible dependency rules plus env/checksum metadata.

## Dependencies

This file depends on almost every major compiler layer: `rustc_ast`, `rustc_expand`, `rustc_parse`, `rustc_resolve`, `rustc_lint`, `rustc_middle`, `rustc_hir_analysis`, `rustc_hir_typeck`, MIR build/transform/borrowck crates, metadata, incremental compilation, session/config/output utilities, codegen traits, and trait solving. It also uses filesystem/env APIs for dependency output and Windows macro-loading path handling.

## Integration Points

- Query provider registration is the main integration point for downstream compiler phases and backend overrides.
- `create_and_enter_global_ctxt` exposes the `'tcx` lifetime root used by nearly all later compiler queries.
- `LintStoreExpandImpl`, `early_lint_checks`, and delayed-lint emission connect parse/expand/lowering diagnostics with the lint framework.
- `write_dep_info` integrates with Cargo and build systems via dep-info, env tracking, file tracking, profile inputs, debugger visualizers, and binary dependency tracking.
- `start_codegen` integrates frontend analysis with backend `CodegenBackend` implementations and metadata emission.
- Crate-name and crate-type collection coordinate command-line options, crate attributes, target capabilities, and backend support.

## Risks

- Many functions rely on `Steal`, query ordering, arena allocation, and one-time query feeds; changing order can introduce ICEs or hidden incremental bugs.
- Dep-info generation mixes normalized source-map paths with unnormalized file metadata and environment tracking, so path escaping and hashing changes can affect Cargo rebuild correctness.
- Macro expansion temporarily changes `PATH` on Windows, which is inherently global state.
- Crate-type and feature gating run early and affect both diagnostics and output planning; regressions can change user-visible compiler behavior.
- `run_required_analyses` intentionally continues after some errors, so adding new forced queries can cascade diagnostics or ICE on invalid code.

## Test/Build Signals

Relevant signals include `rustc_interface` unit tests for session/options hashing, UI tests for crate names/types, macro expansion, dep-info, lints, and incremental behavior, plus full compiler stage builds. Local targeted checks would be `x test compiler/rustc_interface`, `x test tests/ui --stage 1` for diagnostics touched by pass ordering, and incremental/dep-info suites when editing `write_dep_info` or query providers.
