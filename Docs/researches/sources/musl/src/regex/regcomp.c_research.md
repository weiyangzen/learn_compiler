# Research: sources/musl/src/regex/regcomp.c

## Purpose
Compiles POSIX regular expressions into TRE internal automata, parsing atoms/branches, tags, assertions, bracket classes, repetitions, and locale-aware character data. The source is 2959 lines and belongs to the `regex` portion of the requested subset.

## Important APIs/data structures
- `regcomp`: `int regcomp(regex_t *restrict preg, const char *restrict regex, int cflags)`.
- `regfree`: `void regfree(regex_t *preg)`.
- Internal helpers: `tre_ast_new_node`, `tre_ast_new_literal`, `tre_ast_new_iter`, `tre_ast_new_union`, `tre_ast_new_catenation`, `tre_stack_new`, `tre_stack_destroy`, `tre_stack_num_objects`, `tre_stack_push`, `tre_compare_lit`, `add_icase_literals`, `parse_bracket_terms`, ... .
- Data structures declared or shaped here: `(anonymous)`, `tre_stack_rec`, `tre_stack_item`, `literals`, `neg`.
- Important macros/constants: `EMPTY`, `ASSERTION`, `TAG`, `BACKREF`, `IS_SPECIAL`, `IS_EMPTY`, `IS_ASSERTION`, `IS_TAG`, `IS_BACKREF`, `declare_pushf`, `declare_popf`, `STACK_PUSH`, ... .
- ABI/error constants referenced: `REG_BADBR`, `REG_BADPAT`, `REG_BADRPT`, `REG_EBRACE`, `REG_EBRACK`, `REG_ECOLLATE`, `REG_ECTYPE`, `REG_EESCAPE`, `REG_EPAREN`, `REG_ERANGE`, `REG_ESPACE`, `REG_ESUBREG`, `REG_EXTENDED`, `REG_ICASE`, `REG_NEWLINE`, `REG_NOSUB`, `REG_OK`.

## Control flow
- Control flow includes about 360 visible branch/loop constructs, 132 returns, and 11 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.
- For the regex/pattern engine, parsing or execution progresses through nested helper routines; preserving invariants between parsed nodes, tags, and match-state transitions is more important than individual branch order.

## Dependencies
- Included headers: `<string.h>`, `<stdlib.h>`, `<regex.h>`, `<limits.h>`, `<stdint.h>`, `<ctype.h>`, `"tre.h"`, `<assert.h>`.
- Observable helper/library calls: `realloc`, `memcpy`, `memset`, `qsort`, `regcomp`, `regfree`.
- Memory-management calls present: `realloc`.

## Integration points
- Calls other symbols in this listed subset such as `tre_mem_destroy` from `sources/musl/src/regex/tre-mem.c`.
- Integrates with POSIX regex/glob/fnmatch APIs and with applications expecting stable pattern syntax, match results, and allocation/error behavior.

## Risks
- Pattern engines are vulnerable to parser corner cases, locale/multibyte handling, allocation failure paths, and exponential behavior if invariants break.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Malformed patterns, multibyte boundaries, and large repetitions are high-risk inputs for parser correctness and excessive CPU or memory use.

## Test/build signals
- Build signal: compiling `sources/musl/src/regex/regcomp.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`REG_BADBR`, `REG_BADPAT`, `REG_BADRPT`, `REG_EBRACE`, `REG_EBRACK`, `REG_ECOLLATE`, `REG_ECTYPE`, `REG_EESCAPE`) through success and failure cases.
- Runtime signal: pattern tests should cover literals, classes, anchors, alternation, repetition bounds, multibyte input, no-match behavior, and allocation/error cases.
