# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_batt.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_batt.sql`
Purpose: computes battery-related aggregates, merged wakelock spans, screen-state/suspend joins, power averages, charge-based power estimate, and serializes `AndroidBatteryMetric`.

Important symbols/configuration: includes battery/suspend/counter interval modules; creates `android_batt_wakelocks_merged`, `suspend_slice_` shim, `screen_state_span`, `power_mw_intervals`, `charge_diff_mw`; output has counters, aggregates, and suspend periods.

Dependencies/integration: relies on promoted counters like `ScreenState` and `batt.power_mw`, plus `android_battery_charge` and `android_suspend_state`.

Risks: average-power and charge-difference math assumes valid endpoints and monotonic trace coverage; comments note compatibility shim and legacy naming dependency.

Study notes: dense metric with interval algebra and multiple derived tables; one of the more stateful Android SQL metrics.
