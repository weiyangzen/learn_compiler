# Research: sources/sparse/options.c

## Purpose
`options.c` owns Sparse command-line option parsing and the global configuration state that controls preprocessing, diagnostics, target selection, warning flags, architecture ABI choices, debug dumps, and optimization passes.

## Important APIs/Data Structures
- Global option variables include `standard`, `preprocess_only`, `optimize_level`, `fpasses`, `fdump_ir`, warning globals such as `Wbitwise`, and architecture globals such as `arch_m64`, `arch_big_endian`, and `arch_os`.
- `struct flag`, `struct val_map`, and `struct mask_map` describe switch tables and suboption mappings.
- Public APIs are `char **handle_switch(char *arg, char **next)` and `void handle_switch_finalize(void)`.
- Handler families cover `-D`, `-U`, `-I`, `-include`, `-isystem`, `-std=`, `-m*`, `-f*`, `-W*`, `--arch`, `--os`, `--param`, and `--version`.

## Control Flow
`handle_switch()` dispatches by the first switch character, while long options go through `handle_long_options()`. Most handlers consume zero or one extra argv element and return the updated `next` pointer. Generic helpers match boolean/inverted flags, parse numeric arguments, map named enum values, and apply comma-separated masks. Finalization normalizes forced-off `-Wno-*` and debug flags, and derives `Wdeclarationafterstatement` from the selected C standard.

## Dependencies
Includes `options.h`, `lib.h`, `machine.h`, and `target.h`, plus C library headers. It calls `add_pre_buffer()`, `die()`, `xasprintf()`, target parsing/configuration hooks, and architecture-specific `parse_march` hooks.

## Integration Points
- Feeds the preprocessor by adding synthetic directives for `-D`, `-U`, `-I`, `-isystem`, `-idirafter`, `-nostdinc`, and command-line include files.
- Feeds parser behavior through `standard` and warning globals.
- Feeds optimizer behavior through `fpasses`, `fdump_ir`, and optimization-level globals.
- Feeds predefined macro generation via GCC version, hosted/freestanding, target, PIC/PIE, and ABI settings.

## Risks
- Many options intentionally ignore unknown GCC switches, so misspelled Sparse-specific options may be silently accepted.
- Global mutable state means option parsing order matters, especially include-path directives and target selection.
- Several handler tables contain duplicated names (`hosted`, `designated-init`), which is harmless but easy to misread during maintenance.
- `cmdline_include` has a fixed limit of 20 entries.

## Test/Build Signals
- Build catches table signature mismatches and missing target constants.
- Useful tests should cover option forms with attached and separated arguments, inverse flags, `-std` effects on warning defaults, include path ordering, and `-fpasses` masks.
