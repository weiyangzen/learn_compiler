# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/famous_defs.rs

## Purpose

This file defines `FamousDefs`, an IDE-specific helper for finding well-known standard-library, core, alloc, test, and proc-macro definitions from a crate context. It intentionally lives outside HIR known-path infrastructure so IDE-only paths do not become compiler-significant.

## Important APIs and Data Structures

- `FamousDefs<'a, 'b>(pub &'a Semantics<'b, RootDatabase>, pub Crate)`: tuple struct carrying the semantic database and the crate used as the lookup starting point.
- Lang crate accessors: `std`, `core`, `alloc`, `test`, and `proc_macro` call `find_lang_crate` with the corresponding `LangCrateOrigin`.
- Well-known definition accessors return typed HIR handles:
  - Traits such as `core_cmp_Ord`, `core_convert_FromStr`, `core_convert_From`, `core_convert_Into`, `core_convert_TryFrom`, `core_convert_TryInto`, `core_convert_Index`, `core_default_Default`, `core_iter_Iterator`, `core_iter_IntoIterator`, `core_ops_Deref`, `core_ops_DerefMut`, `core_convert_AsRef`, `core_convert_AsMut`, `core_borrow_Borrow`, `core_borrow_BorrowMut`, `core_ops_Drop`, `core_marker_Copy`, `core_marker_Sized`, `core_future_Future`, `core_fmt_Display`, and `alloc_string_ToString`.
  - Enums such as `core_option_Option`, `core_result_Result`, and `core_ops_ControlFlow`.
  - Modules such as `core_iter`.
  - Macros such as `core_macros_builtin_derive`, `core_macros_todo`, and `core_macros_unimplemented`.
  - Functions such as `core_mem_drop`.
- `builtin_crates`: returns an iterator over available builtin language crates among std, core, alloc, test, and proc_macro.
- Private typed lookup helpers: `find_trait`, `find_macro`, `find_enum`, `find_module`, and `find_function`.
- Private core lookup helpers: `find_lang_crate` and `find_def`.

## Control Flow

Public accessors encode paths as colon-separated strings such as `core:iter:traits:iterator:Iterator`. Typed helpers call `find_def` and pattern-match the returned `ScopeDef` into the expected HIR type, returning `None` if the path exists but has a different kind.

`find_lang_crate` first checks whether the current crate itself has the requested `CrateOrigin::Lang`. If not, it scans direct dependencies for a crate with the requested language origin and returns the dependency crate. It does not recursively traverse dependency graphs.

`find_def` parses the path by taking the last segment as the final item name and the first segment as the language crate name. It converts the first segment with `LangCrateOrigin::from`, rejects `Other`, finds the language crate, walks child modules by segment name, then searches the final module scope for a matching name. The resulting `ScopeDef` is returned to the typed helper.

## Dependencies

- Uses `base_db::{CrateOrigin, LangCrateOrigin}` to identify builtin language crates.
- Uses HIR handles and APIs: `Crate`, `Enum`, `Function`, `Macro`, `Module`, `ScopeDef`, `Semantics`, and `Trait`.
- Uses `crate::RootDatabase` as the concrete database type for semantic queries.
- Depends on HIR methods such as `origin`, `dependencies`, `root_module`, `children`, `name`, and `scope`.

## Integration Points

`FamousDefs` is used by IDE features that need stable access to standard library concepts without hard-coding HIR internals at every call site. In this listed set, `defs.rs` uses it to find primitive documentation modules in std. Other likely consumers include assists, diagnostics, hover, completion, and code generation features that need to recognize traits like `Iterator`, `Default`, `From`, `Into`, `Deref`, or builtins like `Option` and `Result`.

The file comment documents an important testing integration: rust-analyzer tests do not include core or std by default, so tests that depend on `FamousDefs` should include minicore declarations such as `//- minicore: iterator, ord, derive`.

## Risks

- Lookup is name and module-path based. Standard library module reorganizations can break accessors until paths are updated.
- `find_lang_crate` only checks the current crate and direct dependencies. If a relevant language crate is available only transitively, lookup returns `None`.
- `find_def` uses displayed child module names and module scopes. Ambiguity or renamed modules are not handled beyond exact string matching.
- Typed helper methods silently return `None` on kind mismatch, which is convenient for callers but can hide path drift.
- Tests must provide minicore or real std/core crates. Without them, these helpers legitimately return `None`, so feature tests can accidentally miss FamousDefs-dependent branches.

## Test and Build Signals

This file has no local tests. Build coverage comes from compiling `ide-db` and downstream callers. Behavioral tests should cover direct current-crate language origins, direct dependencies for std/core/alloc/test/proc_macro, successful typed lookup for each famous accessor used by IDE features, kind mismatch returning `None`, missing minicore/std returning `None`, and standard-library path changes. Hover or assist tests that use minicore are practical integration signals.
