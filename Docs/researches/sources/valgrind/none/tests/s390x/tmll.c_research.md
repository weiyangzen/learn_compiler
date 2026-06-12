# Research: sources/valgrind/none/tests/s390x/tmll.c

## Purpose
Directly tests `tmll` condition-code generation without relying on `ipm` for CC extraction. It is the non-spechelper counterpart to the `tmll` branch tests and focuses on test-under-mask semantics.

## Important APIs/Data Structures
`get_cc()` decodes the current condition code by trying `brc` masks and writing a byte result, deliberately avoiding `ipm`. `check_cc()` compares expected and actual CC values and prints either `OK` or a detailed mismatch.

## Control Flow
The `tmll` test function executes six low-halfword mask cases, including mixed selected bits with different leftmost selected bits. After each inline instruction, it calls `get_cc()` and `check_cc()`. `main()` calls the test function and exits normally.

## Dependencies
Uses `<stdio.h>` and inline s390x assembly. It has no local header dependency and is intentionally self-contained.

## Integration Points
Provides baseline CC coverage for `tmll` in the s390x none tests and helps distinguish instruction CC bugs from `ipm` bugs.

## Risks
The CC-reading helper itself depends on correct branch behavior, so branch translation defects can affect the apparent instruction result. The test is s390x-only.

## Test/Build Signals
Passing output is a sequence of `OK` lines. Mismatch text gives expected and actual CC values for quick diagnosis.
