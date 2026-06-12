# Research: sources/uclibc-ng/libc/misc/regex/regcomp.c

## Purpose

`regcomp.c` is the compile half of uClibc-ng's GNU/glibc-derived regular expression engine. It translates POSIX, GNU, and BSD-style regular expression patterns into the internal `re_dfa_t` representation used by the matcher included from `regexec.c`. The file owns public compile/free/error entry points, pattern syntax selection, fastmap generation, parse-tree construction, parse-tree lowering, NFA/DFA node construction, epsilon-closure analysis, bracket expression parsing, and cleanup of compile-time and compiled-state allocations.

## Important APIs and Data Structures

- Public entry points implemented here are `re_compile_pattern`, `re_set_syntax`, `re_compile_fastmap`, `regcomp`, `regerror`, `regfree`, `and BSD-compatible re_comp when _REGEX_RE_COMP or __UCLIBC__` is defined.
- Internal compiler entry point `re_compile_internal` initializes `regex_t`/`re_dfa_t`, builds a `re_string_t` over the pattern, parses the expression, analyzes the parse tree, optionally optimizes UTF-8 patterns, creates context-specific initial DFA states, and tears down temporary compile storage.
- `re_dfa_t is the compiled automaton container allocated through regex_t::buffer; this file fills nodes`, `nexts`, `edests`, `eclosures`, `inveclosures`, `state_table`, `init_state*`, `subexp_map`, `and flags such as nbackref`, `has_plural_match`, `and has_mb_node`.
- `bin_tree_t` is the temporary parse tree. The compiler stores it in chunked `bin_tree_storage_t` arenas and later lowers it into node arrays.
- `re_token_t represents lexical tokens`, `parse-tree operators`, `and NFA nodes. Important token kinds include CHARACTER`, `SIMPLE_BRACKET`, `COMPLEX_BRACKET`, `OP_BACK_REF`, `OP_PERIOD`, `ANCHOR`, `OP_ALT`, `OP_DUP_ASTERISK`, `OP_OPEN_SUBEXP`, `OP_CLOSE_SUBEXP`, `CONCAT`, `and SUBEXP`.
- `re_node_set` stores sorted integer node sets used for epsilon destinations and closures.
- Bracket compilation uses `bitset_t` for single-byte character classes and `re_charset_t` for multibyte/range/class metadata when `RE_ENABLE_I18N` is enabled.

## Control Flow

`regcomp converts POSIX cflags into GNU syntax bits`, `allocates preg->fastmap`, `applies REG_NEWLINE`, `REG_ICASE`, `and REG_NOSUB`, `calls re_compile_internal`, `normalizes REG_ERPAREN to REG_EPAREN`, `and computes the fastmap on success. re_compile_pattern follows the GNU API path`, `using global re_syntax_options; re_comp` keeps a single static pattern buffer for BSD compatibility.

`re_compile_internal` resets the target `regex_t`, allocates or reuses `re_dfa_t`, calls `init_dfa`, constructs a normalized pattern `re_string_t`, invokes `parse`, then invokes `analyze`. The `parse` pipeline tokenizes with `peek_token`/`fetch_token`, builds alternation with `parse_reg_exp`, concatenation with `parse_branch`, atoms and anchors/classes/groups with `parse_expression`, subexpressions with `parse_sub_exp`, duplication operators with `parse_dup_op`, and bracket expressions with `parse_bracket_exp`.

`analyze` performs compiler passes over the parse tree. It optionally optimizes nested subexpressions, lowers `SUBEXP` nodes into open/body/close subexpression tokens, computes each subtree's first node, computes next links, links NFA node destinations, calculates epsilon closures, and calculates inverse closures only when regexec-side pruning may need them. The tree walk helpers avoid recursion by using parent pointers because parse trees can be very unbalanced.

Fastmap generation starts at `re_compile_fastmap`, visits all context-specific initial states, and marks bytes that may start a match. Character, bracket, period, multibyte, and end-of-regex nodes all have dedicated handling.

## Dependencies

This file is not compiled as a standalone translation unit in the uClibc-ng build. `regex.c includes regex_internal.h`, `regex_internal.c`, `regcomp.c`, `and regexec.c into one compilation unit. As a result`, `regcomp.c depends directly on static helpers and type definitions from regex_internal.h and regex_internal.c`, including string construction/destruction, node-set manipulation, DFA node allocation, and state acquisition.

It depends on `<regex.h>` for public types and syntax/error constants, libc allocation and string routines, ctype/wctype routines, locale/code-set detection, and uClibc visibility/linkage macros such as `libc_hidden_def` and `weak_function`. I18N-dependent branches depend on wide-character conversion functions and `RE_ENABLE_I18N`.

## Integration Points

- `regex.c` is the build-facing integration point; `Makefile.in` compiles only `regex.c` for this directory when `UCLIBC_HAS_REGEX` is enabled.
- `regexec.c consumes the compiled regex_t/re_dfa_t state: initial states`, `state tables`, `node arrays`, `closures`, `backreference maps`, `subexpression maps`, `has_mb_node`, `has_plural_match`, and fastmaps.
- `regex_internal.c supplies re_string_construct`, `re_string_destruct`, `re_dfa_add_node`, `re_acquire_state_context`, `re_node_set_*`, `and free_state`, all called from this file.
- The public API contract is POSIX `regcomp`/`regerror`/`regfree`, GNU `re_compile_pattern`/`re_compile_fastmap`/`re_set_syntax`, and BSD `re_comp`.
- Locale and wide-character integration affects bracket ranges, equivalence classes, character classes, case folding, and UTF-8 optimization.

## Risks

- Memory ownership is distributed across parse-tree tokens, duplicated tree tokens, DFA nodes, bracket bitsets, multibyte charsets, state table entries, and work arenas. Incorrect `duplicated` handling can double-free or leak class payloads.
- Error paths are complex: many parser helpers return `NULL` with `*err` set, while allocation failure in tree duplication or closure expansion must free partially built structures through shared cleanup paths.
- The static BSD `re_comp_buf` is global state and may be problematic for thread safety or reentrancy.
- `used_bkref_map` and `completed_bkref_map` are bitset-word sized but some shifts use `1 << idx`, so assumptions around supported backreference indexes and integer width matter.
- Epsilon-closure calculation can duplicate nodes to encode constraints and may grow node arrays during analysis; overflow and reallocation handling are critical.
- Locale/collation support has large disabled `#if 0` blocks and simplified non-glibc behavior. Behavior for complex collating elements is intentionally limited.
- Fastmap behavior for multibyte and case-insensitive matching depends on the same locale assumptions as string normalization.

## Test and Build Signals

- Build signal: `sources/uclibc-ng/libc/misc/regex/Makefile.in` sets `CSRC-y := regex.c` and includes the resulting object in `libc-$(UCLIBC_HAS_REGEX)`, so compile coverage for this file occurs through the aggregate `regex.c`.
- Source integration signal: `regex.c` defines uClibc feature macros, includes `regex_internal.h`, then includes this file before `regexec.c`.
- Functional test signals should cover POSIX basic and extended `regcomp`, `REG_NEWLINE`, `REG_ICASE`, `REG_NOSUB`, `regerror truncation behavior`, `regfree`, `GNU syntax switching with re_set_syntax`, fastmap correctness, bracket classes/ranges, escaped operators, invalid patterns, subexpressions, bounded repetitions, and backreferences.
- I18N build variants should test UTF-8 mode, wide-character case folding, multibyte bracket expressions, and locale-driven class behavior when `__UCLIBC_HAS_WCHAR__` and locale support are enabled.
