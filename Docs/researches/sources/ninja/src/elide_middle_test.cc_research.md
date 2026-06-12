# Research: sources/ninja/src/elide_middle_test.cc

## Purpose

Tests string middle-elision behavior with and without ANSI color escape sequences.

## Important APIs/Data Structures

Defines a local `ElideMiddle` copy wrapper and gtest cases for unchanged strings, tiny widths, middle replacement, and ANSI color preservation macros.

## Control Flow

Tests compare exact output strings for many widths, including zero to three character ellipses and cases where red/reset sequences occur in the elided gap.

## Dependencies

Depends on `elide_middle.h` and `test.h`.

## Integration Points

Protects display code from regressions that would exceed terminal width or drop color reset sequences.

## Risks

Exact byte expectations mean any intentional change to ellipsis placement or ANSI treatment requires test updates. It does not cover wide Unicode display widths.

## Test/Build Signals

Run with the unit test suite; pass signal is exact equality for all width/output pairs.
