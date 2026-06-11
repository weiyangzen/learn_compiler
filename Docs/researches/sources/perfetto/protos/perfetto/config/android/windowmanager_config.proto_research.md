# Research: sources/perfetto/protos/perfetto/config/android/windowmanager_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/windowmanager_config.proto`
Defines `WindowManagerConfig` for `android.windowmanager`. Key enums are `LogFrequency`, `LogLevel`, and `LogMode`, controlling when snapshots happen, how much detail is emitted, and whether subsequent packets are full dumps or incremental patches. Integration role is tuning the fidelity/overhead tradeoff for window hierarchy traces. Risks are either high overhead (`VERBOSE`, `FULL_STATE`) or incomplete context if incremental mode is consumed without the initial full state.
