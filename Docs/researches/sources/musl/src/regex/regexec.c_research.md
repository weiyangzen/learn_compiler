# Research: sources/musl/src/regex/regexec.c

## Purpose
Executes compiled POSIX regular expressions using TRE matching engines, submatch tracking, approximate matching support structures, and ABI-compatible result reporting. The source is 1028 lines and belongs to the `regex` portion of the requested subset.

## Important APIs/data structures
- `regexec`: `int regexec(const regex_t *restrict preg, const char *restrict string, size_t nmatch, regmatch_t pmatch[restrict], int eflags)`.
- Internal helpers: `tre_tag_order`, `tre_neg_char_classes_match`, `tre_tnfa_run_parallel`, `tre_tnfa_run_backtrack`, `tre_fill_pmatch`.
- Data structures declared or shaped here: `(anonymous)`, `tre_backtrack_struct`.
- Important macros/constants: `GET_NEXT_WCHAR`, `IS_WORD_CHAR`, `CHECK_ASSERTIONS`, `CHECK_CHAR_CLASSES`, `BT_STACK_MBSTATE_IN`, `BT_STACK_MBSTATE_OUT`, `BT_STACK_MBSTATE_IN`, `tre_bt_mem_new`, `tre_bt_mem_alloc`, `tre_bt_mem_destroy`, `BT_STACK_PUSH`, `BT_STACK_POP`, ... .
- ABI/error constants referenced: `REG_ESPACE`, `REG_ICASE`, `REG_NEWLINE`, `REG_NOMATCH`, `REG_NOSUB`, `REG_NOTBOL`, `REG_NOTEOL`, `REG_OK`.

## Control flow
- Control flow includes about 125 visible branch/loop constructs, 19 returns, and 11 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- For the regex/pattern engine, parsing or execution progresses through nested helper routines; preserving invariants between parsed nodes, tags, and match-state transitions is more important than individual branch order.

## Dependencies
- Included headers: `<stdlib.h>`, `<string.h>`, `<wchar.h>`, `<wctype.h>`, `<limits.h>`, `<stdint.h>`, `<regex.h>`, `"tre.h"`, `<assert.h>`.
- Observable helper/library calls: `calloc`, `memset`, `strncmp`, `regexec`.
- Memory-management calls present: `calloc`.

## Integration points
- Integrates with POSIX regex/glob/fnmatch APIs and with applications expecting stable pattern syntax, match results, and allocation/error behavior.

## Risks
- Pattern engines are vulnerable to parser corner cases, locale/multibyte handling, allocation failure paths, and exponential behavior if invariants break.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Malformed patterns, multibyte boundaries, and large repetitions are high-risk inputs for parser correctness and excessive CPU or memory use.

## Test/build signals
- Build signal: compiling `sources/musl/src/regex/regexec.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`REG_ESPACE`, `REG_ICASE`, `REG_NEWLINE`, `REG_NOMATCH`, `REG_NOSUB`, `REG_NOTBOL`, `REG_NOTEOL`, `REG_OK`) through success and failure cases.
- Runtime signal: pattern tests should cover literals, classes, anchors, alternation, repetition bounds, multibyte input, no-match behavior, and allocation/error cases.
