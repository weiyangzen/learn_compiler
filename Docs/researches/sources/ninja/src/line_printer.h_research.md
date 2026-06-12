# Research: sources/ninja/src/line_printer.h

## Purpose
Declares the terminal progress-output helper used by Ninja status reporting.

## Important APIs/Data Structures
- `LinePrinter` constructor initializes terminal capability state.
- `LineType` distinguishes full printing from width-elided status lines.
- Public methods expose smart-terminal and color capability, status printing, newline printing, and console locking.

## Control Flow
The header defines the state model: a current status line can be overwritten, normal output can force a fresh line, and console locking defers status output until unlocked.

## Dependencies
Includes `<stddef.h>` and `<string>`, with an opaque Windows console pointer under `_WIN32`.

## Integration Points
Consumed primarily by `status_printer.h/.cc`. The interface isolates terminal details from build progress accounting.

## Risks
Callers must pair `SetConsoleLocked(true)` and `false` around console edges. Misusing `Print` for multi-line text can disturb status-line state.

## Test/Build Signals
Build coverage comes through status printing. Manual signals include correct behavior under `TERM=dumb`, smart terminals, `CLICOLOR_FORCE`, and Windows consoles.
