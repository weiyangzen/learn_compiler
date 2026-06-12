# Research: sources/uclibc-ng/libc/misc/regex/regexec.c

## Purpose

`regexec.c is the execution half of the uClibc-ng regular-expression engine. It exposes POSIX regexec`, `GNU-compatible re_match`, `re_search`, `re_match_2`, `re_search_2`, register-copy helpers, and the internal DFA/NFA simulation needed to search strings, compute submatch ranges, process constraints, handle backreferences, and support multibyte matching when enabled.

## Important APIs and Data Structures

Important public APIs are `regexec`, `re_match`, `re_search`, `re_match_2`, `re_search_2`, `re_set_registers`, `and weak re_exec. Internal data structures include re_match_context_t for input state`, `DFA pointer`, `state logs`, `backreference entries`, `and subexpression tracking; re_sift_context_t for backward pruning; re_dfastate_t and re_node_set for cached DFA states; regmatch_t and struct re_registers` for match offsets; and fail-stack entries used by submatch backtracking.

## Control Flow

`regexec` validates execution flags, derives the start and length, locks the compiled DFA when thread support is enabled, and calls `re_search_internal`. The GNU entry points normalize ranges, concatenate two strings when needed, allocate `pmatch`, optionally compile the fastmap, and translate POSIX results into GNU return conventions. `re_search_internal` creates an input buffer, selects start positions with fastmap acceleration, reconstructs the string buffer around each candidate start, calls `check_matching`, and then fills `pmatch` through `set_regs` when submatches are required. Matching advances through transition tables in `transit_state`, merges multibyte and backreference destinations into the state log, and prunes impossible paths backward before final register extraction.

## Dependencies

The file depends on regex internals supplied by the surrounding regex implementation: compiled DFA fields in `regex_t`, `re_string_* input helpers`, `node-set operations`, `state acquisition/cache APIs`, `token types such as OP_BACK_REF`, `OP_OPEN_SUBEXP`, `and END_OF_RE`, `allocation macros`, `constraint macros`, `and optional RE_ENABLE_I18N wide-character support. It also uses libc locking under __UCLIBC_HAS_THREADS__`, string/memory functions, and errno-style regex error codes.

## Integration Points

This file integrates compiled patterns from `regcomp.c` with the exported regex ABI. It is the bridge between POSIX callers using `regexec`, GNU regex callers using `re_search*`, the internal DFA cache, fastmap compilation, locale/multibyte support, and hidden libc symbols such as `libc_hidden_def(regexec)`.

## Risks

The risk profile is high because correctness depends on subtle state-log invariants, context constraints, start-offset normalization, and backreference pruning. Memory growth paths in `extend_buffers`, fail-stack expansion, and backreference caches must preserve ownership on errors. Multibyte and case-folding paths can diverge from single-byte behavior. Long or adversarial regexes with nested empty subexpressions and backreferences are especially likely to expose performance or correctness bugs.

## Test/Build Signals

Build signals include compiling with and without `RE_ENABLE_I18N`, `with and without uClibc thread support`, `and with regex debug assertions. Test signals should include POSIX regexec conformance`, `GNU re_search* return-value semantics`, `REG_STARTEND`, `REG_NOTBOL`, `REG_NOTEOL`, empty matches, nested captures, backreferences, fastmap searches in both directions, and multibyte bracket/period behavior.
