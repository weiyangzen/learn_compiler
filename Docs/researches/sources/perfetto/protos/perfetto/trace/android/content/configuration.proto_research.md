# Research: sources/perfetto/protos/perfetto/trace/android/content/configuration.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/content/configuration.proto`
Purpose: Android resource/device/global configuration dump. Key symbols: `ConfigurationProto`, `ResourcesConfigurationProto`, `DeviceConfigurationProto`, `GlobalConfigurationProto`; field `mnc` is privacy-annotated, `locales` is deprecated, and `window_configuration` nests the app/window config schema. Dependencies: imports window configuration, locale, and privacy option definitions. Integration role: reused broadly in window manager and other Android state snapshots. Risks/study: mixture of deprecated and replacement fields (`locales` vs `locale_list`) suggests compatibility burden; privacy annotations affect downstream export policy, not wire shape.
