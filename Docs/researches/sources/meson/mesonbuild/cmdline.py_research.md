# Research: sources/meson/mesonbuild/cmdline.py

## Purpose

`cmdline.py` centralizes Meson's shared command-line option parsing and persistence for setup, configure, and dist-like commands. It reads and writes `meson-private/cmd_line.txt`, registers built-in options with argparse, parses `-Doption=value`, and prevents conflicting built-in and `-D` option usage.

## Important APIs/Data Structures

- `SharedCMDOptions` protocol describes expected argparse namespace fields: `cmd_line_options`, `builtin_keys`, `d_keys`, `cross_file`, and `native_file`.
- `CmdLineFileParser` is a `ConfigParser` variant preserving case and using only `=` as delimiter.
- File helpers: `get_cmd_line_file()`, `read_cmd_line_file()`, `write_cmd_line_file()`, and `update_cmd_line_file()`.
- Formatting helper: `format_cmd_line_options()`.
- Argparse actions:
  - `KeyNoneAction` records an option key with `None`.
  - `BuiltinAction` stores built-in option values directly in `cmd_line_options`.
  - `KeyValueAction` parses `KEY=VAL` for `-D`.
- `register_builtin_arguments()` adds all built-in and per-machine options.
- `parse_cmd_line_options()` validates overlaps and orders `buildtype` before related options.

## Control Flow

On reconfiguration, `read_cmd_line_file()` loads saved options from `meson-private/cmd_line.txt`, overlays current command-line values, resets builtin tracking, restores cross/native file lists if not supplied, and marks loaded options as `-D` keys.

During argument parsing, built-in options and `-D` entries write `OptionKey` values into the same `cmd_line_options` dictionary while recording which syntax was used. `parse_cmd_line_options()` rejects duplicate specification through both syntaxes and reorders explicit `buildtype`.

Persistence writes `[options]` and `[properties]` sections. Updates mutate only the saved `[options]` section when possible and remove keys whose new value is `None`.

## Dependencies

- `argparse`, `ast`, `configparser`, `os`, `shlex`, and typing helpers.
- `options` module for built-in option metadata, default formatting, and command-line names.
- `OptionKey` for canonical option addressing.
- `MesonException` for validation failures.

## Integration Points

- Meson setup/configure command parsers call `register_builtin_arguments()` and `parse_cmd_line_options()`.
- Build directories persist command-line state in `meson-private/cmd_line.txt`.
- Core option handling later consumes the `OptionKey -> value` map.
- Native and cross file selections are preserved across reconfigure through the `[properties]` section.

## Risks

- `ast.literal_eval()` expects trusted Meson-written list representations; corrupted files can raise or misconfigure file lists.
- `update_cmd_line_file()` rewrites only options and does not update cross/native file properties unless it falls back to full write.
- Values are stored as strings, so type validation is deferred to option processing.
- Conflict detection reports only one overlapping option if multiple overlaps exist.
- `KeyNoneAction` and `KeyValueAction` assume one argument despite argparse's list shape.

## Test/Build Signals

- `cmd_line.txt` should contain `[options]` and `[properties]` after setup.
- Reconfigure should preserve previous `-D`, cross-file, and native-file values unless overridden.
- Passing both `-Dbuildtype=...` and `--buildtype ...` should raise `MesonException`.
- `format_cmd_line_options()` should shell-quote values and include cross/native file switches.
