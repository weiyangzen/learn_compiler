# Research: sources/perfetto/protos/perfetto/config/android/user_list_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/user_list_config.proto`
Defines `AndroidUserListConfig` for `android.user_list`. Repeated `user_type_filter` is an allowlist controlling which exact Android user-type strings remain visible; all others are normalized to `android.os.usertype.FILTERED`. Integration role is privacy/granularity control for user metadata emission. Risk is reduced analytical value if expected user types are omitted, and there is no regex support.
