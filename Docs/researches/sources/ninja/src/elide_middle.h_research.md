# Research: sources/ninja/src/elide_middle.h

## Purpose

Declares the middle-elision helper for terminal-facing strings.

## Important APIs/Data Structures

Exports `void ElideMiddleInPlace(std::string& str, size_t max_width)` and documents that ANSI color sequences are preserved while non-color sequences are ignored.

## Control Flow

Callers pass a mutable string and maximum visible width; the implementation mutates only when visible content exceeds that width.

## Dependencies

Depends on `<cstddef>` and `<string>`.

## Integration Points

The API can be used by status printers or tools that need compact path/command display.

## Risks

Because the function mutates in place, callers needing the original value must copy before calling. Width is byte/ANSI-aware rather than full terminal grapheme-aware.

## Test/Build Signals

Compiled with `elide_middle.cc`; unit and performance tests provide behavioral and timing signals.
