# Research: sources/perfetto/protos/perfetto/config/android/inputmethod_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/inputmethod_config.proto`
Defines `InputMethodConfig` for `android.inputmethod` with three boolean switches: `client`, `service`, and `manager_service`. Purpose is selective tracing enablement across client-side IME usage, `InputMethodService`, and `InputMethodManagerService`. Integration role is feature scoping across Android IME subsystems. Risk is partial traces if only one tier is enabled.
