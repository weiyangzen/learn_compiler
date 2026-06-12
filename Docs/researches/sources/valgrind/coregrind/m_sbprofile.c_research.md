# Research: sources/valgrind/coregrind/m_sbprofile.c

## Purpose
This module prints superblock profiling reports. It collects top superblock profile entries from the translation table, formats cumulative and per-block scores, optionally dumps detailed translated-block information, and resets profile counters for subsequent intervals.

## Important APIs and Data Structures
`VG_(get_and_show_SB_profile)(ULong ecs_done)` is the only exported function in this file. It chooses how many entries to request, calls `VG_(get_SB_profile)`, and passes the result to the local formatter.

`show_SB_profile()` consumes an array of `SBProfEntry` values. Each entry carries an address and score. The static `n_profiles` counter numbers emitted profile blocks. The module also uses `DiEpoch cur_ep = VG_(current_DiEpoch)()` and `VG_(get_fnname_w_offset)` to resolve addresses to function names.

## Control Flow
`VG_(get_and_show_SB_profile)` defines two reporting sizes: 200 entries for end-of-run reports (`ecs_done == 0`) and 20 entries for interval reports. It asks the translation table for the highest-scoring entries and total score, then delegates all output to `show_SB_profile`.

`show_SB_profile` prints a banner, total score, and a ranked summary. It skips empty entries and zero-score entries. Percentages are guarded against division by zero. If `VG_(clo_profyle_flags) > 0`, it emits a detail section: for each top block it discards existing translations at the address and retranslates with debug/detail flags so the translation machinery prints expanded block information. It then repeats the summary in reverse order for readers scanning upward from the detail output.

## Dependencies
The file depends on translation-table profiling (`pub_core_transtab.h`), debug info lookup (`pub_core_debuginfo.h`), translation control (`pub_core_translate.h`), and command-line options (`pub_core_options.h`). Output uses core libc print helpers and assertions.

## Integration Points
The scheduler calls `VG_(get_and_show_SB_profile)` through `maybe_show_sb_profile()` when `--profile-sbs` interval reporting is active. End-of-run logic elsewhere can pass `ecs_done == 0` for a full-run report. Detailed output integrates with translation invalidation and retranslation, so this module can force the translator to emit block detail for hot addresses.

## Risks
The detail mode intentionally discards and retranslates code, so it can perturb translation-cache state during profiling. The code uses the current debug-info epoch for all addresses, with a local FIXME noting that this may not be generally correct across debug-info epochs. Output volume can be high when detail flags are enabled. Percent calculations use floating point in core code, which is acceptable here but means this module is not suitable for preload-side constraints.

## Test and Build Signals
Useful signals are successful builds with `pub_core_sbprofile.h` declarations, runtime output under `--profile-sbs`, interval reports triggered by scheduler event counts, and end-of-run reports with 200-entry capacity. Tests should check zero-score/empty-entry filtering, zero-total percentage handling, symbolized address output, and detail-mode interaction with `VG_(discard_translations)` and `VG_(translate)`.
