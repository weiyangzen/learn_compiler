# Research: sources/yasm/modules/preprocs/nasm/nasm-pp.c

## Purpose
Implements the imported NASM macro preprocessor used by Yasm's NASM and TASM-compatible preprocessing paths. It tokenizes input, processes `%` directives, expands single-line and multi-line macros, manages include and conditional stacks, and emits malloc-owned preprocessed source lines through the `Preproc nasmpp` interface.

## Important APIs/Data Structures
`Preproc nasmpp` exposes `pp_reset`, `pp_getline`, and `pp_cleanup`. Core structures are `Token` for tokenized source, `SMacro` for `%define`-style macros, `MMacro` for `%macro` and `%rep` bodies, `Line` for stored token lines, `Include` for file/include expansion frames, `Cond` for conditional assembly state, and `Context` for `%push`/`%pop` local macro scopes. Hash tables `smacros[NHASH]` and `mmacros[NHASH]` store macro definitions; token blocks and a freelist reduce token allocation overhead.

## Control Flow
`pp_getline` first injects built-in, standard, and pre-defined lines, then repeatedly sources token lists from pending macro expansion or `read_line`. It expands multi-line macro parameters, dispatches `do_directive`, records macro bodies when `defining` is active, suppresses dead conditional branches, expands single-line macros with `expand_smacro`, attempts `expand_mmacro`, and finally `detoken`s tokens to text. `do_directive` handles includes, conditionals, `%define`, `%macro`, `%rep`, `%assign`, context directives, TASM-only directives, and line control.

## Dependencies
The file depends on Yasm utility allocation, integer and expression APIs, NASM compatibility declarations from `nasm.h` and `nasmlib.h`, and wrapper hooks from `nasm-pp.h`. Expression evaluation is delegated through the `evalfunc evaluate` callback supplied by `nasm-preproc.c`; errors are routed through the installed `efunc`.

## Integration Points
`nasm-preproc.c` calls `nasmpp.reset/getline/cleanup` and uses `pp_pre_include`, `pp_pre_define`, `pp_pre_undefine`, `pp_builtin_define`, and `pp_extra_stdmac` for command-line and built-in definitions. Include processing reports dependencies through `nasm_preproc_add_dep`. TASM mode is controlled by global flags declared in `nasm.h`.

## Risks
This file is stateful and global-heavy, so lifecycle bugs can leak across preprocessing passes if `pp_cleanup` modes are wrong. Directive behavior depends on subtle token ownership rules, macro recursion suppression, and conditional state; small changes can affect many NASM compatibility cases. TASM compatibility is intertwined with normal NASM directive processing. Long-line handling, `%rep` termination, nested macro state, and source-location synchronization are high-risk areas.

## Test/Build Signals
NASM preprocessor tests in `sources/yasm/modules/preprocs/nasm/tests` exercise long lines, large integer `%if`, decimal `%assign`, nested `%rep`, macro EOF errors, include errors, scope errors, and 16-argument macro substitution. TASM tests indirectly cover TASM branches through `-p tasm`. Build success requires this file through the NASM preprocessor module wiring.
