# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/battery_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/battery_tests.py`
- Purpose: stdlib test for `android.battery` module.
- Important symbols: `Battery(TestSuite)`, inline battery packet, `INCLUDE PERFETTO MODULE android.battery`, query of `android_battery_charge`.
- Dependencies/integration: validates derived `power_mw` and field projection from raw battery proto fields.
- Risks/study notes: output shows `energy_counter_uwh` becomes null despite input presence, so module semantics are worth checking separately if that is unexpected.
