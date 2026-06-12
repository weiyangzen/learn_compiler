# Research: sources/uclibc-ng/libc/stdlib/stdlib.c

## Purpose

`sources/uclibc-ng/libc/stdlib/stdlib.c` is the shared implementation body for many small stdlib entry points. Individual wrapper files define `L_*` selectors and include this file to compile one function or related helper group per object.

## Important APIs and Data Structures

Important APIs include integer conversion helpers `_stdlib_strto_l/_stdlib_strto_ll`, `wide conversion helpers`, `atoi/atol family`, `qsort/qsort_r`, `multibyte conversion routines`, `rpmatch`, and aliases for compatible integer-width variants. Data structures include parser accumulators, locale encoding macros, multibyte state, and qsort partition/swap state.

## Control Flow

Control flow is primarily conditional compilation: each `L_*` selector activates a function block. Runtime paths include numeric scanning with base/sign/overflow handling, qsort partitioning and recursion/iteration, and multibyte or wide conversion loops controlled by locale encoding.

## Dependencies

Direct dependencies: `<limits.h>`, `<stdint.h>`, `<stdint.h>`, `<inttypes.h>`, `<ctype.h>`, `<errno.h>`, `<assert.h>`, `<unistd.h>` Selected implementation gates include L__stdlib_mb_cur_max, L_abs, L_atof, L_atoi, L_atol, L_atoll, L_bsearch, L_labs, L_llabs, L_mblen, L_mbstowcs, L_mbtowc, L_qsort, L_qsort_r, L_rpmatch, L_strtol, L_strtoll, L_wcstombs, L_wctomb.

## Integration Points

It integrates with numerous one-line wrapper translation units in stdlib, allowing the build to keep separate objects and symbols while sharing parser and utility logic.

## Risks

Risks include cross-wrapper regressions when shared helpers change, locale/wchar configuration drift, overflow and end-pointer compatibility in conversion APIs, and alias mistakes across integer type widths.

## Test and Build Signals

Signals are compiling every wrapper that includes this file, plus stdlib tests for numeric conversion boundaries, qsort comparator behavior, multibyte conversion, and locale-dependent cases.
