# Research: sources/ninja/src/line_printer.cc

## Purpose
Implements terminal-aware line printing for progress updates, including overprinting, elision, color capability detection, and buffering while console jobs own stdout.

## Important APIs/Data Structures
- `LinePrinter::Print`, `PrintOnNewLine`, `SetConsoleLocked`, and private `PrintOrBuffer`.
- State flags `smart_terminal_`, `supports_color_`, `have_blank_line_`, and `console_locked_`.
- Buffers `line_buffer_` and `output_buffer_` preserve output during console locks.

## Control Flow
Construction probes terminal capabilities using `isatty`/`TERM` on POSIX or console APIs on Windows, with `CLICOLOR_FORCE` override. `Print` either buffers, rewrites the current line, elides to terminal width, clears the rest of the line, or falls back to newline printing. Unlocking flushes buffered full-line output and redraws the latest status line.

## Dependencies
Uses OS terminal APIs, `elide_middle.h`, and `util.h`. Windows paths use console handles and optionally ANSI virtual terminal processing.

## Integration Points
`StatusPrinter` owns a `LinePrinter` for build status, command output, and console pool coordination.

## Risks
Terminal behavior is platform-sensitive. Width detection failures can wrap lines. Lock buffering must preserve ordering between subprocess output and status redraws.

## Test/Build Signals
No direct test in this subset; integration signals are clean progress output in smart and dumb terminals, Windows console behavior, and status-printer tests for formatting before printing.
