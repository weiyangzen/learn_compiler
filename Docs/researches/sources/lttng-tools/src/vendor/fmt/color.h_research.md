# Research: sources/lttng-tools/src/vendor/fmt/color.h

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/fmt/color.h`
Purpose: Adds ANSI color/emphasis styling to `fmt` formatting and printing.

Important symbols/configuration:
- Enumerations: `color` (CSS-like RGB names), `terminal_color` (8/16-color terminal palette), `emphasis` (bold, italic, underline, etc.).
- `rgb` packs 24-bit color.
- `detail::color_type` is a tagged union over RGB vs terminal color.
- `text_style` composes optional foreground/background plus emphasis and supports `operator|`.
- Styling helpers: `fg(...)`, `bg(...)`, `styled(...)`.
- Escape generation: `detail::ansi_color_escape`, `make_foreground_color`, `make_background_color`, `make_emphasis`, `reset_color`.
- Public styled formatting/printing overloads and `formatter<detail::styled_arg<T>, Char>`.

Dependencies:
- Only includes `format.h`, then relies on fmt core buffer/output facilities.

Integration role:
- Extends fmt’s formatting pipeline by injecting ANSI escape sequences before/after normal formatting.
- Works both as top-level styled `print/format` overloads and as per-argument styling via `styled(...)`.

Risks:
- ANSI escapes are always emitted; no terminal capability detection or Windows console adaptation is visible here.
- `text_style::operator|=` rejects OR-ing terminal colors once a foreground/background is already set unless both are RGB, via `report_error`.
- Styling reset is unconditional after styled output, which is correct for isolated writes but can interfere with intentionally nested/manual escape handling outside fmt.

Study notes:
- `styled_arg` integrates cleanly with normal formatter dispatch, so styling is layered rather than duplicating format logic.
- The split between truecolor RGB and terminal palette handling lives entirely in `ansi_color_escape`.
