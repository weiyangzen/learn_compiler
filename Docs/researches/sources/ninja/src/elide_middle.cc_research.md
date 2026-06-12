# Research: sources/ninja/src/elide_middle.cc

## Purpose

Shortens long terminal strings by replacing their center with dots while preserving visible width and ANSI color state.

## Important APIs/Data Structures

Defines internal `AnsiColorSequenceIterator`, `VisibleInputCharsIterator`, and exported `ElideMiddleInPlace(std::string&, size_t)`.

## Control Flow

A fast path handles strings without escape bytes by replacing the middle span in place. The ANSI path counts visible width, computes visible left/right spans, copies left input, appends a truncated ellipsis, preserves escape sequences inside the removed gap, and appends the remaining tail.

## Dependencies

Depends on `elide_middle.h`, `assert.h`, and `string.h`; ANSI parsing is local and only recognizes color `ESC[...m` sequences.

## Integration Points

Intended for status or diagnostic output where long paths/commands must fit terminal widths without breaking color formatting.

## Risks

It ignores non-color ANSI sequences, assumes byte-wise visible width, and does not handle wide or combining Unicode characters. Very small widths intentionally return zero to three dots plus preserved color resets.

## Test/Build Signals

Covered by `elide_middle_test.cc`; speed is sampled by `elide_middle_perftest.cc`.
