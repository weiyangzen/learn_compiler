# Research: sources/musl/src/regex/fnmatch.c

## Purpose
Implements POSIX `fnmatch`, evaluating shell-style patterns with bracket classes, escapes, pathname boundaries, period rules, and multibyte characters. The source is 321 lines and belongs to the `regex` portion of the requested subset.

## Important APIs/data structures
- `fnmatch`: `int fnmatch(const char *pat, const char *str, int flags)`.
- Internal helpers: `str_next`, `pat_next`, `casefold`, `match_bracket`, `fnmatch_internal`.
- Important macros/constants: `END`, `UNMATCHABLE`, `BRACKET`, `QUESTION`, `STAR`.
- ABI/error constants referenced: `FNM_CASEFOLD`, `FNM_LEADING_DIR`, `FNM_NOESCAPE`, `FNM_NOMATCH`, `FNM_PATHNAME`, `FNM_PERIOD`.

## Control flow
- Control flow includes about 79 visible branch/loop constructs, 39 returns, and 1 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.
- For the regex/pattern engine, parsing or execution progresses through nested helper routines; preserving invariants between parsed nodes, tags, and match-state transitions is more important than individual branch order.

## Dependencies
- Included headers: `<string.h>`, `<fnmatch.h>`, `<stdlib.h>`, `<wchar.h>`, `<wctype.h>`, `"locale_impl.h"`.
- Observable helper/library calls: `memcpy`, `fnmatch`.

## Integration points
- Integrates with POSIX regex/glob/fnmatch APIs and with applications expecting stable pattern syntax, match results, and allocation/error behavior.

## Risks
- Pattern engines are vulnerable to parser corner cases, locale/multibyte handling, allocation failure paths, and exponential behavior if invariants break.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Malformed patterns, multibyte boundaries, and large repetitions are high-risk inputs for parser correctness and excessive CPU or memory use.

## Test/build signals
- Build signal: compiling `sources/musl/src/regex/fnmatch.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`FNM_CASEFOLD`, `FNM_LEADING_DIR`, `FNM_NOESCAPE`, `FNM_NOMATCH`, `FNM_PATHNAME`, `FNM_PERIOD`) through success and failure cases.
- Runtime signal: pattern tests should cover literals, classes, anchors, alternation, repetition bounds, multibyte input, no-match behavior, and allocation/error cases.
