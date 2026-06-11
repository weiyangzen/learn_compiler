# Research: sources/perfetto/protos/perfetto/trace/evdev.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/evdev.proto`
Purpose: evdev input protocol tracing, including device inventory and live events. Key symbols: `EvdevEvent` with `InputEvent`/add/remove `oneof`, `EvdevDevice`, nested `Identifier`, `AbsInfo`, `AxisMap`, `SlotValuesMap`, and several proto `map<>` fields for capabilities/state. Dependencies: self-contained. Integration role: low-level HID tracing complementary to higher-level Android input event schemas. Risks/study: maps encode sparse state with implied zero defaults; multi-touch state is split between general axis state and `abs_mt_states`.
