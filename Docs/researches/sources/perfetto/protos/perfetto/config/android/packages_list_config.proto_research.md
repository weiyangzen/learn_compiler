# Research: sources/perfetto/protos/perfetto/config/android/packages_list_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/packages_list_config.proto`
Defines `PackagesListConfig` for `android.packages_list`. Core configuration includes exact-match `package_name_filter`, full-match `package_name_regex_filter`, and `only_write_on_cpu_use_every_ms` to switch from startup dump to activity-driven emission. Integration role is package metadata capture, optionally narrowed to packages seen using CPU. Risks are under-reporting due to filter mismatch or CPU-use gating; comments explicitly note regex support only from a newer Perfetto/Android version.
