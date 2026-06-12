# Research: sources/rust/compiler/rustc_middle/src/hooks/mod.rs

## Purpose

This file defines `TyCtxt` hooks: plain function-pointer extension points that let downstream compiler crates provide behavior callable from `rustc_middle` without turning every operation into a query. Hooks avoid query caching and incremental machinery for operations that need late binding but not query semantics.

## Important APIs and Data Structures

- `declare_hooks!`: macro that generates `TyCtxt` methods, a `Providers` struct of function pointers, and `Default` providers that panic if unassigned.
- `hooks::Providers`: copyable table of hook implementations.
- Generated `TyCtxt` methods for:
  - `try_destructure_mir_constant_for_user_output`
  - `const_caller_location`
  - `is_eligible_for_coverage`
  - `import_source_files`
  - `expn_hash_to_expn_id`
  - `def_path_hash_to_def_id_extern`
  - `should_codegen_locally`
  - `alloc_self_profile_query_strings`
  - `save_dep_graph`
  - `verify_query_key_hashes`
  - `validate_scalar_in_layout`
  - `build_mir_inner_impl`
  - `encode_query_values`
- `default_hook`: cold panic path for missing provider assignment.

## Control Flow

At compiler setup time, downstream crates fill `hooks::Providers` with concrete functions. A caller invokes `tcx.some_hook(...)`; the generated method dispatches to `(self.hooks.some_hook)(self, ...)`. If a hook was not assigned, the default function panics with a bug message.

## Dependencies

The file depends on MIR types, query on-disk cache encoder, `Ty`, `TyCtxt`, def IDs, def path hashes, crate numbers, expansion IDs/hashes, source symbols, and session stable crate IDs.

## Integration Points

Hooks connect `rustc_middle` to crates that own implementation-heavy behavior, such as MIR construction, codegen-locality decisions, coverage eligibility, dep graph saving, query cache encoding, source-file imports for incremental cache decoding, and constant pretty-printing helpers.

## Risks

Hooks are not cached queries, so callers must not assume query dependency tracking, memoization, or incremental replay behavior. Missing provider initialization causes an ICE through `default_hook`. Since hooks are function pointers, signatures must be kept stable across provider and caller changes. Hooks that save or drop caches, such as `save_dep_graph`, have strict ordering requirements.

## Test and Build Signals

Build success verifies generated methods and provider signatures. Bootstrap integration validates that all required providers are assigned. Feature-specific tests cover individual hooks, including MIR building, coverage instrumentation, incremental cache encoding/saving, and external def path hash recovery.
