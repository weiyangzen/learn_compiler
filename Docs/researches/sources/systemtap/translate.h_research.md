# Research: sources/systemtap/translate.h

Source group: `group-007672-eb10d83da4ac`
Grouped report: `Docs/researches/groups/group-007672-eb10d83da4ac_research.md`

## `sources/systemtap/translate.h`
Purpose: declares the translation pass entry points and the `unparser` interface that backend code generators implement to emit translated probe/module code.

Important symbols/configuration:
- `struct unparser` is the central abstraction for code emission. Its methods cover common header output, global declarations/initialization, module lifecycle hooks, function/probe emission, and identifier mangling.
- `emit_common_header()` documents the expected generated runtime scaffolding: constants like `MAXNESTING`, `MAXCONCURRENCY`, `MAXSTRINGLEN`, session-state enum/storage, and per-context state.
- `emit_global*()` and `emit_global_param()` separate declaration, initialization, and backend-specific parameter/setup paths.
- `emit_module_init()`, `emit_module_refresh()`, `emit_module_exit()`, plus kernel-specific init/exit hooks, suggest multiple runtime targets with different activation models.
- `c_localname`, `c_globalname`, `c_funcname` are mandatory name-mangling helpers for any external codegen user.
- `prepare_translate_pass(systemtap_session&)` runs pre-cache translation prep; comment says it can affect the hashed name.
- `translate_pass(systemtap_session&)` is the main translation stage entry.

Dependencies:
- Depends on AST/parser domain types from `staptree.h` and `parse.h` (`vardecl`, `functiondecl`, `derived_probe`, `systemtap_session`).
- Includes `translator-output.h`, so implementations are expected to emit through that formatting/output abstraction.

Integration role:
- This header is the contract between the parsed SystemTap script representation and concrete code-generation backends.
- Comments indicate it supports both kernel-module and dyninst-style targets, so callers likely choose a concrete `unparser` per backend.

Risks:
- Heavy reliance on comments for required output shape means interface misuse is easy if an implementation omits undocumented invariants.
- Pure virtual API is broad; backend drift or partial implementation could cause subtle translation differences.
- Name mangling is centralized by convention rather than type-safe wrappers, so bypassing these helpers risks symbol collisions in generated C/kernel code.

Study notes:
- Trace concrete subclasses of `unparser` to understand actual target backends and how lifecycle methods map to generated files.
- The split between `prepare_translate_pass` and `translate_pass` is important for cache key correctness.
