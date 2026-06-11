# Research: sources/perfetto/protos/perfetto/common/android_energy_consumer_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/android_energy_consumer_descriptor.proto`
- Purpose: describe Android power/energy consumers.
- Important symbols: `AndroidEnergyConsumer` carries id, ordinal, type, name; `AndroidEnergyConsumerDescriptor` repeats those entries.
- Integration role: metadata schema for power/energy reporting, likely cross-linking with energy breakdown packets via `energy_consumer_id`.
- Risks: ids and ordinals must stay semantically aligned with Android power HAL output.
