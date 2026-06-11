# Research: sources/perfetto/protos/perfetto/config/android/pixel_modem_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/pixel_modem_config.proto`
Defines `PixelModemConfig` for `android.pixel.modem`. Key symbols are `EventGroup` (`LOW_BANDWIDTH`, `HIGH_AND_LOW_BANDWIDTH`) plus `pigweed_hash_allow_list` and `pigweed_hash_deny_list`; comments state allowlist wins over denylist. Integration role is modem-event selection and narrowing by hash identifiers. Risk is silent over-filtering if hash lists are wrong or stale.
