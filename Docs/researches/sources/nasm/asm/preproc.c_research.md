# Research: sources/nasm/asm/preproc.c

## Purpose

`preproc.c` implements NASM's macro preprocessor. Its own top-level comment describes the main pipeline: `pp_getline()` obtains tokenized lines from macro expansion or from input/stdmac/predef text, `tokenize()` converts source text to token lists, multi-line macro parameters are expanded, directives are handled, single-line and multi-line macros are expanded, and `detoken()` turns tokens back into assembler text.

The file is intentionally stateful. It owns preprocessor configuration, macro tables, include stack, context stack, conditional assembly state, built-in preprocessor functions, standard macro package loading, dependency tracking, listing/debug hooks, and cleanup across assembler passes and sessions.

## Important APIs and Data Structures

- Public entry points implemented here include `pp_init()`, `pp_reset()`, `pp_getline()`, `pp_cleanup_pass()`, `pp_cleanup_session()`, `pp_include_path()`, `pp_pre_include()`, `pp_pre_define()`, `pp_pre_undefine()`, `pp_pre_command()`, `pp_input_fopen()`, `pp_suppress_error()`, and `pp_error_list_macros()`.
- `struct Token` is the internal token node. It stores a token type, length, next pointer, and inline-or-heap text storage. Helper routines such as `tok_text()`, `set_text()`, `new_Token()`, `dup_Token()`, `steal_Token()`, and token-list helpers maintain ownership.
- `struct SMacro` represents single-line macros and magic preprocessor functions. It stores the name, expansion list or callback, parameter template, minimum parameter count, recursion/in-progress flags, case sensitivity, and alias state.
- `struct smac_param` and `enum sparmflags` describe single-line macro parameters, including evaluated numeric parameters, stringified parameters, no-strip parameters, greedy/varadic/optional parameters, conditional quote behavior, unsigned numeric output, defaults, and radix formatting.
- `struct MMacro` represents multi-line macros and `%rep` blocks. It stores parameter range, defaults, nolist flags, recursion/depth state, expansion `Line` list, invocation-local parameters, rotation, captured labels, source location, debug macro metadata, and reference-counted expansion/definition stack links.
- `struct Line` holds tokenized lines in macro definitions and expansion queues. A non-NULL `finishes` marks macro or `%rep` end sentinels.
- `struct Include` is the include/stdmac/input stack frame. It stores file or preloaded standard-macro input, conditional stack, macro expansion queue, listing/line suppression counters, macro stack, source location, and line increment bookkeeping.
- `struct Context` stores `%push`/`%pop` context stack frames and context-local single-line macro tables.
- `struct Cond` and `enum cond_state` implement per-include conditional assembly state.
- `FileHash` caches include/pathsearch results through `struct file_hash_entry`.
- `smacros` and `mmacros` are hash tables for single-line and multi-line macros. They use case-insensitive buckets plus linked lists for case-sensitive aliases and overloads.
- Deadman counters (`smacro_deadman`, `mmacro_deadman`) enforce macro token and recursion limits.

## Control Flow

Initialization starts with `pp_init()`, which records command-line preprocessor options and allocates `%use` package tracking. Each pass calls `pp_reset()`: it resets stacks/configuration, opens the top-level input file, seeds source tracking and dependencies, enables final-pass debug/listing flags, and, unless trivial preprocessing is requested, loads standard and magic macros through `pp_reset_stdmac()`.

`pp_getline()` repeatedly calls `pp_tokline()` until a real token list is produced or all include frames are exhausted. `pp_tokline()` is the central loop. It first drains macro expansion queues, handling macro-end sentinels, `%rep` repetition, line/listing nesting, debug macro boundaries, source macro tracking, and reference-count cleanup. If no expansion line is pending, it reads from the current input source with `read_line()`, which delegates to file input or standard macro/predefine input, then tokenizes with `tokenize()`.

After a line is available, `pp_tokline()` suppresses it when the current conditional state is non-emitting. If the line is active and no multi-line macro is currently being defined, `expand_mmac_params()` expands `%0`, `%1`, `%+1`, `%-1`, `%{x:y}`, `%[...]`, `%%local`, `%?`, and `%??` constructs against the current multi-line macro invocation. Then `do_directive()` recognizes and executes preprocessor directives. If no directive consumed the line, defining mode records the line in the current `MMacro`; otherwise the line is expanded by `expand_smacro()` and possibly by `expand_mmacro()`.

`do_directive()` is the major dispatcher. It handles line directives, pragmas, TASM-style stack helpers, `%clear`, includes/requires/dependencies, `%use`, context stack operations, user messages, conditional assembly, `%macro`/`%endmacro` definitions, `%rep`/`%endrep`, exits, single-line macro definitions/undefinitions, string/token helpers, `%assign`, alias options, and null directives. It has special guards for suppressed conditional branches and macro-definition mode so nested directives are either processed or stored as literal macro body lines as appropriate.

Single-line macro expansion is iterative. `expand_smacro()` initializes recursion/token limits, then `expand_smacro_noreset()` repeatedly scans identifiers with `expand_one_smacro()`, parses arguments with `count_smacro_args()` and `parse_smacro_args()`, expands via `expand_smacro_with_params()`, and performs implicit and explicit token pasting through `paste_tokens()`. Magic preprocessor functions are stored as `SMacro` definitions with callback functions such as `stdmac_strcat()`, `stdmac_substr()`, `stdmac_env()`, `stdmac_pathsearch()`, and `%is...()` wrappers.

Multi-line macro expansion starts in `expand_mmacro()`. It checks for a macro call, optionally after a leading label, resolves overloads in `is_mmacro()`, normalizes arguments and defaults, creates an end sentinel, records invocation-local data on the `MMacro`, pushes duplicated expansion lines onto `istk->expansion`, handles label capture through `%00`, updates listing/source debug levels, and returns control to `pp_tokline()` for normal line-by-line expansion.

Include handling flows through `inc_fopen_search()` and `inc_fopen()`. These search the include path, cache exact and resolved paths, record dependency entries, support probes for `%iffile`/pathsearch functions, enforce `%require` once-per-pass behavior, and report missing needed includes. `pp_input_fopen()` exposes this path-aware opening for other modules that need to reopen source files.

Cleanup is split by lifetime. `pp_cleanup_pass()` diagnoses unfinished `%macro` or `%rep`, pops contexts, frees macro tables, drains include frames, and emits macro debug information on final/debug passes. `pp_cleanup_session()` frees session-wide `%use` tracking, predefinitions, token blocks, and include-path state.

## Dependencies

This file depends directly on NASM core headers and services: character classification (`nctype.h`), assembler globals (`nasm.h`, `assemble.h`), allocation/string/list helpers (`nasmlib.h`), diagnostics (`error.h`), directive/token definitions (`preproc.h`, `pptok.h`, `tokens.h`, `tables.h`), hash tables (`hashtbl.h`), quoting (`quote.h`), expression scanning/evaluation (`stdscan.h`, `eval.h`), listing output (`listing.h`), and debug output (`dbginfo.h`).

Runtime dependencies are also visible through global callback tables and globals used in this file: `lfmt` for listing, `dfmt` for debug information, `ofmt->stdmac` for output-format macro packages, `globl` assembler defaults, `nasm_limit[]` recursion/token/parameter limits, pass state helpers, source location helpers, `%use` package lookup, and standard macro arrays.

## Integration Points

- The assembler obtains preprocessed source one line at a time from `pp_getline()`.
- Source tracking is integrated through `src_set()`, `src_update()`, `src_macro_push()`, `src_macro_pop()`, and macro error-listing helpers.
- Listing output is integrated at read, include, macro, and expanded-line points through `lfmt`.
- Debug formats can receive include events, single-line macro definitions, and multi-line macro invocation trees through `dfmt` hooks.
- Dependency generation is integrated by adding source and include paths to `deplist` and by `%depend`/`%depend()` helpers.
- The expression evaluator is integrated through `ppscan()`, which adapts token lists to `evaluate()`.
- Include/pathsearch functions integrate with both directives (`%include`, `%require`, `%pathsearch`, `%depend`) and function-style magic macros (`%pathsearch()`, `%depend()`, `%realpath()`).
- Context-local macro lookup connects `%push`/`%pop` context frames, `%$` macro names, and local-label detokenization.
- Built-in standard macros and `%use` packages are loaded as virtual include sources via `pp_start_stdmac()` and `pp_add_stdmac()`.

## Risks

Token ownership is delicate. Many routines mutate linked lists in place, reverse token streams, steal text buffers, or splice list tails; a small ownership error can cause leaks, double frees, lost tokens, or stale `next` pointers. Heap-vs-inline token text also makes length invariants important.

Macro expansion has several compatibility-sensitive behaviors. `ppconf.sane_empty_expansion` changes legacy handling of empty multi-line macro arguments and defaults. Token pasting and implicit concatenation can change whether identifiers are seen as macro names. Alias following can loop unless `in_progress` guards are preserved.

Reference counting for `MMacro` is a hard correctness boundary. Macro definitions, expansion stacks, finish sentinels, include stacks, and source macro tracking all hold references. Incorrect `get_mmacro()`, `pop_mmacro()`, or stack transition logic can free active macros or leak definitions.

Conditional suppression is intentionally partial. Directives that close or change conditionals must still be processed in dead branches, while most other directives are ignored. Errors are suppressed through `pp_suppress_error()` depending on current conditional state; changing this can hide or surface diagnostics unexpectedly.

Include-path caching mixes exact, searched, probe-only, dependency, and `%require` semantics. Incorrect cache flags can cause stale negative lookups, missed dependencies, duplicate `%require` opens, or wrong real-path reporting.

The macro recursion/deadman limits are shared across iterative expansion loops. Relaxing or bypassing them risks unbounded preprocessing; making them too aggressive can reject valid nested macro code.

Debug and listing behavior is interleaved with functional expansion. Nolist counters, line counters, macro sentinel processing, and debug invocation nesting must remain balanced across normal expansion, `%exitmacro`, `%exitrep`, zero-count `%rep`, include EOF, and fatal cleanup.

## Test and Build Signals

Build signals include successful compilation of `preproc.c` with the token/directive tables generated for `pptok.h`, `pp_directives`, `pp_token_hash()`, and `pp_tasm_token_hash()`, plus all referenced listing/debug/output-format interfaces.

Functional test signals should cover plain source passthrough, `%include` and include-path search, dependency mode, `%require` once-per-pass behavior, `%line` and `#line` source updates, `%use` package loading, `%pragma preproc sane_empty_expansion`, context stack macros, local labels, and TASM compatibility directives.

Macro-specific signals should cover parameterless and parameterized single-line macros, `%xdefine`, `%assign`, `%defstr`, `%deftok`, aliases and undef-alias behavior, magic functions, greedy/optional/string/evaluated parameters, token pasting, recursive macro limit diagnostics, multi-line macro overloading/defaults/rotation, captured labels via `%00`, `%rep` repetition and exits, nested macro definitions, and conditional assembly inside macros.

Diagnostics/listing/debug signals include correct warning/error suppression in dead conditionals, useful macro expansion traces from `pp_error_list_macros()`, balanced listing include/macro nesting, emitted single-line macro debug definitions, and final-pass multi-line macro debug output when the debug backend requests it.
