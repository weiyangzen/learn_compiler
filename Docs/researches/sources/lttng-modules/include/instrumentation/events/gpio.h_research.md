# Research: sources/lttng-modules/include/instrumentation/events/gpio.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/gpio.h`
- Purpose: Very small trace set for GPIO direction and value operations.
- Important symbols/configuration: Two standalone events, `gpio_direction` and `gpio_value`, each logging pin number plus simple mode/result fields.
- Dependencies/integration: No version gating or deep kernel dependencies beyond the generic LTTng tracepoint macros.
- Risks/study notes: Low complexity; useful mainly as a baseline example of simple event definition structure.
