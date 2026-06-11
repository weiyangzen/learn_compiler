# Research: sources/perfetto/protos/perfetto/config/android/android_sdk_sysprop_guard_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_sdk_sysprop_guard_config.proto`
Defines `AndroidSdkSyspropGuardConfig` for the `android.sdk_sysprop_guard` data source. Key fields are `surfaceflinger_skia_track_events`, `hwui_skia_track_events`, and `hwui_package_name_filter`; comments document concrete system property names and the non-reversible runtime effect until process restart. Integration role is as a control-plane toggle for routing Skia tracing to Perfetto `track_event` rather than ATrace, but it explicitly does not collect events itself. Main risk is broad blast radius: omitting `hwui_package_name_filter` makes HWUI changes global, and users must also enable `track_event` for actual trace visibility.
