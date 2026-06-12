# Research: sources/yasm/libyasm/tests/value-samesym.asm

## Purpose
Tests cancellation of the same external symbol inside an address expression.

## Important APIs/Data Structures
Declares `extern RW` and uses `mov [eax + (RW + 22032) - (RW + 23056)], eax`.

## Control Flow
Expression simplification should cancel the matching `RW - RW` symbolic terms and leave an absolute displacement difference.

## Dependencies
Depends on external symbol handling, additive expression scanning, same-symbol cancellation, and x86 effective address encoding.

## Integration Points
Integrates with `value_finalize_scan`, which explicitly handles same symrec pairs even when external.

## Risks
Risk is requiring relocations for a symbol that mathematically cancels, or failing to fold the numeric displacement.

## Test/Build Signals
Signal is successful assembly without unresolved relocation for the canceled symbol pair.
