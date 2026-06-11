# Research: sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/gen-many-event-classes.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-many-event-classes/gen-many-event-classes.cpp`
Purpose: configurable UST test application that emits many tracepoint classes across multiple generated providers, with rich file-based synchronization.

Important symbols/configuration: `app_config` captures iteration count, wait duration, sync file paths, per-iteration gating, and optional end-event emission; `parse_arguments()` uses `argpar`; `run_application()` coordinates ready/start/last/exit sync points and calls `emit_all_events()` or `emit_one_event()`; `should_quit` and `set_signal_handler()` come from `signal-helper.hpp`.

Dependencies/integration: built with generated `emit-events.*`, internal exception/fmt/optional utilities, and test `utils.h`. `environment.py` launches this binary for multi-event-class scenarios.

Risks: argument parsing uses `std::atoi`, so invalid numeric input silently becomes `0`; synchronization is entirely file-based and busy-wait dependent; if `after_each_iter` deletion fails, later iterations stall.

Study notes: this binary is tailored for stressing event-rule scale and multi-provider emission, not just raw event count.
