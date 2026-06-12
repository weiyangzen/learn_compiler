# Research: sources/nasm/test/test.inc

## Purpose
Shared include macro library for NASM tests that conditionally emits code based on current __BITS__ and ERROR definitions.

## Important APIs/Data Structures
Defines include guard _TEST_INC, boolean assignments w/d/q, and macros _err, _ok, _w, _d, _q, _wd, _dq, and _wq.

## Control Flow
On include, it computes mode flags and defines wrappers; later tests invoke wrappers to include valid or error-only instructions.

## Dependencies
Depends on NASM preprocessor conditionals, __BITS__, macro varargs, and ERROR symbol convention.

## Integration Points
Included by other NASM test fixtures to avoid repeating mode/expected-error gating.

## Risks
Macro naming or condition changes can alter many downstream tests, so edits have broad blast radius.

## Test/Build Signals
No standalone build signal; consumers validate it through their assembly outcomes.
