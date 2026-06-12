# Research: sources/uclibc-ng/libc/misc/regex/regex_internal.h

## Purpose

`regex_internal.h` defines the private data model, macros, inline helpers, and static helper prototypes for the uClibc-ng regex engine. It is the shared contract between the internal string layer, compiler, and executor. The header is included by `regex.c` before the implementation files are textually included into the same translation unit.

## Important APIs and Data Structures

- Feature and portability macros configure gettext stubs, branch prediction, locking stubs or `bits/libc-lock.h`, I18N enablement, allocation helpers, and alloca limits.
- `bitset_t represents 256 single-byte character membership bits. Helpers include bitset_set`, `bitset_clear`, `bitset_contain`, `bitset_empty`, `bitset_set_all`, `bitset_copy`, `and inline bitset_not`, `bitset_merge`, `and bitset_mask`.
- Context constants and predicates represent word, newline, beginning-of-buffer, and end-of-buffer state. Constraint macros `NOT_SATISFY_PREV_CONSTRAINT` and `NOT_SATISFY_NEXT_CONSTRAINT` are used by state creation and execution.
- `re_node_set` is a sorted dynamic array of integer NFA node indexes.
- `re_token_type_t` enumerates character nodes, bracket nodes, backreferences, periods, epsilon operators, tree-only operators, parser-only operators, GNU character-class operators, and escape markers.
- `re_charset_t` stores multibyte bracket-expression payloads when I18N is enabled.
- `re_token_t` is the shared token/node record with a union payload, token type, context constraints, duplication/optional-subexpression flags, I18N flags, and word-character metadata.
- `re_string_t` stores raw input, normalized bytes, optional wide-character buffer, offsets, indexes, stop positions, translation/case flags, newline behavior, word tables, and locale properties.
- `bin_tree_t` and `bin_tree_storage_t` define the temporary compile parse tree and arena chunks.
- `re_dfastate_t`, `re_state_table_entry`, `and re_dfa_t` define compiled automaton states, state-table buckets, node arrays, closures, initial states, syntax flags, subexpression maps, locale flags, and locking.
- `re_match_context_t`, `re_sift_context_t`, `re_fail_stack_t`, and related submatch/backreference structures define executor-side matching state.
- `bracket_elem_t` represents parsed bracket elements as single-byte chars, multibyte chars, equivalence classes, collating symbols, or character classes.

## Control Flow

This header does not execute control flow directly, but it shapes control flow throughout the engine. Parser code creates `re_token_t and bin_tree_t objects using the token enum. Compiler analysis writes into re_dfa_t arrays and re_node_set closures. State creation uses context constants and constraint predicates to decide which nodes are legal for a given entrance context. Execution code uses re_match_context_t`, `re_sift_context_t`, `and re_fail_stack_t` to drive forward matching, backward pruning, submatch reconstruction, and backreference handling.

The header also routes string access through macros such as `re_string_peek_byte`, `re_string_fetch_byte`, `re_string_first_byte`, `re_string_eoi`, `and re_string_skip_bytes`. In I18N builds, inline functions expose character size, wide-character lookup, and collation-element size.

## Dependencies

The header includes standard C headers for assertions, ctype, allocation, and string handling. Optional includes cover `langinfo.h`, `locale.h`, `wchar.h`, `wctype.h`, `stdbool.h`, `and stdint.h. Thread locking depends on __UCLIBC_HAS_THREADS__`; otherwise lock macros compile to no-ops.

The header depends on public regex declarations already being available from `<regex.h> through the aggregate regex.c include order`, `especially reg_errcode_t`, `reg_syntax_t`, `regex_t`, `regmatch_t`, `__RE_TRANSLATE_TYPE`, and regex syntax/error constants.

## Integration Points

- `regex.c` is the direct includer and controls feature macros before this header is parsed.
- `regex_internal.c` implements the static prototypes and inline/macro contracts declared here.
- `regcomp.c` uses nearly every compiler-facing structure: tokens, parse trees, DFA arrays, node sets, bitsets, bracket elements, and charset structures.
- `regexec.c` uses matcher-facing structures: `re_match_context_t`, backreference cache entries, sift contexts, fail stacks, DFA states, transition tables, and string access macros.
- Public `regex_t` embeds the private `re_dfa_t` through its `buffer` pointer; the header defines the actual private layout stored there.

## Risks

- Many helpers are macros rather than functions, so arguments must be side-effect safe and index bounds must already be valid.
- `re_node_set` invariants are implicit: most algorithms require sorted, duplicate-free arrays.
- Bit fields in `re_token_t` and `re_dfastate_t` constrain maximum representable context flags and token metadata. New flags must be checked against existing widths.
- The I18N enablement macro is derived from a conjunction of locale/wide-character feature macros. Small build-configuration changes can alter structure layouts and compiled behavior.
- `re_dfa_t` is shared mutable state protected by an optional libc lock; thread configuration affects whether locking is real or no-op.
- The header intentionally declares many helpers as `static` because the implementation files are textually included. Separate compilation would change linkage assumptions.
- Public and private contracts meet through casts from `regex_t::buffer` to `re_dfa_t *`; ABI or layout changes must preserve how allocation, cleanup, and executor code use that pointer.

## Test and Build Signals

- Build signal: compile both non-I18N and I18N configurations because this header changes types, fields, prototypes, and inline helpers under `RE_ENABLE_I18N`.
- Build signal: compile threaded and non-threaded configurations because `__libc_lock_*` expands differently.
- Static-analysis signal: check macro callers for side effects, signed/unsigned index conversions, and assumptions about `int` lengths for input buffers.
- Runtime test signals should exercise word-boundary anchors, beginning/end buffer anchors, newline anchors, simple and complex bracket expressions, backreferences, submatch tracking, and DFA state interning.
- Memory-layout signal: repeated `regcomp`/`regexec`/`regfree` cycles in different feature builds should validate ownership assumptions embedded in these structures.
