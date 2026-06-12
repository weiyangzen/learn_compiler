# Research: sources/uclibc-ng/libc/misc/regex/regex_internal.c

## Purpose

`regex_internal.c` implements shared helper routines for the regex compiler and executor. It manages normalized input strings, multibyte and case-folding buffers, sorted node sets, DFA node allocation, DFA state interning, and state cleanup. The file is included by `regex.c` before `regcomp.c` and `regexec.c`, making these static helpers available throughout the aggregate regex translation unit.

## Important APIs and Data Structures

- String helpers include `re_string_allocate`, `re_string_construct`, `re_string_realloc_buffers`, `re_string_reconstruct`, `re_string_peek_byte_case`, `re_string_fetch_byte_case`, `re_string_destruct`, `and re_string_context_at`.
- I18N string helpers include `build_wcs_buffer`, `build_wcs_upper_buffer`, `and re_string_skip_chars; single-byte helpers include build_upper_buffer and re_string_translate_buffer`.
- Node-set helpers include `re_node_set_alloc`, `re_node_set_init_1`, `re_node_set_init_2`, `re_node_set_init_copy`, `re_node_set_add_intersect`, `re_node_set_init_union`, `re_node_set_merge`, `re_node_set_insert`, `re_node_set_insert_last`, `re_node_set_compare`, `re_node_set_contains`, `and re_node_set_remove_at`.
- DFA helpers include `re_dfa_add_node`, `re_acquire_state`, `re_acquire_state_context`, `register_state`, `free_state`, `create_ci_newstate`, `and create_cd_newstate`.
- Core structures are defined in `regex_internal.h: re_string_t`, `re_node_set`, `re_token_t`, `re_dfa_t`, `re_dfastate_t`, and state table entries.

## Control Flow

String construction initializes `re_string_t` metadata from raw input, translation tables, case-insensitive mode, and DFA locale properties. `re_string_allocate` reserves buffers without fully populating them, while `re_string_construct` builds the initial normalized buffer. Depending on flags and locale, construction either points `mbs` at the raw bytes, allocates translated/case-folded bytes, or builds wide-character buffers with `WEOF` padding for continuation bytes.

`re_string_reconstruct` slides or rebuilds the normalized window around a new raw index during matching. It preserves context before the window for anchors and word-boundary checks, rebuilds multibyte/case-folded buffers as needed, and handles offset maps when case conversion changes byte length.

Node sets are sorted arrays of node indexes. The set functions allocate, copy, merge, intersect, insert, remove, compare, and search while preserving sorted order. Compiler closure analysis and executor transition logic both rely on these sorted-set invariants.

`re_dfa_add_node appends a token to dfa->nodes`, `growing all parallel arrays (nexts`, `org_indices`, `edests`, `eclosures) together. re_acquire_state and re_acquire_state_context intern DFA states by hashing node sets and`, `for context-dependent states`, `entrance context. create_ci_newstate creates context-independent states; create_cd_newstate removes nodes whose previous-context constraints do not match the requested context. register_state` computes non-epsilon nodes and inserts the state into the hash table.

## Dependencies

This file depends on `regex_internal.h definitions and is included after that header from regex.c. It uses allocation macros re_malloc`, `re_realloc`, `and re_free`, `bitset/context macros`, `token type predicates`, `and internal_function` attributes from the surrounding regex headers.

It depends on standard C string, allocation, ctype, and assertion facilities. I18N branches depend on `mbrtowc`, `wcrtomb`, `mbstate_t`, `wide ctype functions`, `WEOF`, `and locale-dependent mb_cur_max values. It is also tightly coupled to fields initialized by regcomp.c in re_dfa_t`, `such as word_char`, `word_ops_used`, `mb_cur_max`, `is_utf8`, `map_notascii`, `and state_table`.

## Integration Points

- `regcomp.c` calls `re_string_construct` to parse a pattern through the same normalization layer used at execution time, uses `re_dfa_add_node` during parse-tree analysis, uses `re_node_set_*` for closures, and uses `re_acquire_state_context` to create initial states.
- `regexec.c uses re_string_allocate`, `re_string_reconstruct`, string accessors, node-set operations, and state acquisition to execute the DFA lazily over input strings.
- `regex_internal.h` exposes macros that call into functions from this file, such as `re_node_set_remove`.
- `free_dfa_content` in `regcomp.c` calls `free_state` for entries stored in the DFA state table.

## Risks

- `re_string_reconstruct` has complicated invariants around raw indexes, valid lengths, offset maps, and context flags. Bugs here can affect anchors, word boundaries, multibyte matching, and `REG_STARTEND` style execution.
- Case folding in multibyte locales can change byte length; the `offsets_needed` path must keep raw and normalized indexes consistent.
- Node-set operations assume sorted contents and sometimes assume callers do not insert duplicates. Violating that contract can corrupt DFA state identity and transition logic.
- `re_dfa_add_node` grows several parallel arrays. Partial reallocation failure can leave some arrays updated and others not, so callers only see `-1` but memory ownership remains delicate.
- State interning depends on a simple hash of node indexes plus context. Correctness still checks full equality, but performance can degrade with collisions.
- Context-dependent state creation mutates a copied node set while iterating; off-by-one mistakes in removal accounting would change anchor behavior.
- The file is written for single-translation-unit inclusion. Static function names and prototypes are not meant for independent compilation.

## Test and Build Signals

- Build signal: this file is compiled only through `regex.c`, not as a separate object.
- Compiler test signals should include patterns that force DFA node-array growth, epsilon closures, context-dependent initial states, and large node sets.
- Executor test signals should cover `REG_ICASE`, `translation tables via GNU APIs`, `REG_NEWLINE`, `REG_NOTBOL`, `REG_NOTEOL`, zero-length matches, and searches that reconstruct the input window repeatedly.
- I18N test signals should cover UTF-8 input, invalid multibyte bytes, case folds that preserve byte length, case folds that change byte length, and wide word/newline context checks.
- Memory test signals should cover repeated compile/free and execute cycles, allocation-failure injection if available, and state-table cleanup through `regfree`.
