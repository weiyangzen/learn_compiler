# Research: sources/make/src/guile.c

## Purpose
`guile.c` integrates GNU Guile with GNU Make by registering a `$(guile ...)` Make function. When Guile support is compiled in, the function evaluates Scheme code and exposes Make expansion/evaluation helpers to the Guile module `(gnu make)`.

## Important APIs and Data Structures
The main public function is `guile_gmake_setup(const floc *flocp)`, which registers the Make function. With `HAVE_GUILE`, important internal functions include `cvt_scm_to_str()`, `guile_expand_wrapper()`, `guile_eval_wrapper()`, `guile_define_module()`, `guile_init()`, `internal_guile_eval()`, and `func_guile()`.

Static `SCM` values `make_mod` and `obj_to_str` retain the Guile module and object-to-string procedure. The file uses `gmk_expand()`, `gmk_eval()`, and `gmk_add_function()` from the dynamic-object API.

## Control Flow
When `guile_gmake_setup()` runs, it registers a Make function named `guile`. The first call to `func_guile()` initializes Guile exactly once with `scm_with_guile(guile_init, NULL)`. Initialization defines module `(gnu make)`, includes generated `gmk-default.h`, registers Scheme-visible `gmk-expand` and `gmk-eval`, imports the module, and caches `obj-to-str`.

For each non-empty `$(guile ...)` invocation, `func_guile()` evaluates the argument through `scm_with_guile(internal_guile_eval, argv[0])`, converts the result to a locale string, and returns it to Make. `gmk-expand` expands a string as Make syntax; `gmk-eval` evaluates a string as Makefile syntax and returns Scheme false.

When `HAVE_GUILE` is not defined, `guile_gmake_setup()` is a stub that returns success without registering anything.

## Dependencies
The file depends on `makeint.h`, `gnumake.h`, Guile headers under `HAVE_GUILE`, and Make internals from `debug.h`, `dep.h`, `filedef.h`, and `variable.h`. It also includes generated module text from `gmk-default.h`.

## Integration Points
GNU Make setup code calls `guile_gmake_setup()` to make the `guile` function available. The Guile wrappers call the same expansion/evaluation APIs exposed to loadable modules, so behavior aligns with plugin integrations. Debug logging uses the Make debug subsystem.

## Risks
The initialization state is a static integer and the Guile interpreter/module state is process-global. Scheme evaluation can execute arbitrary code and can call back into Make evaluation, so ordering and reentrancy risks are significant. String conversions use locale encodings and must be freed correctly; `guile_eval_wrapper()` allocates `str` but does not free it before returning, which should be reviewed in leak-sensitive paths.

## Test and Build Signals
Build signals include compiling both with and without `HAVE_GUILE`, and against Guile 1.x versus 2.x APIs because `GSUBR_TYPE` and `EVAL_STRING` differ. Runtime tests should verify `$(guile (+ 1 2))`, `(gmk-expand "...")`, and `(gmk-eval "...")`, plus a disabled-Guile build where no Guile function should be available.
