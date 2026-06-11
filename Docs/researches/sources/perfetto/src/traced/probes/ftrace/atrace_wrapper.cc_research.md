# Research: sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.cc`
Implements process-based invocation of `/system/bin/atrace` with stderr capture, timeout handling, and Android-version feature probing. `ExecvAtrace()` forks, redirects stdin/stdout to `/dev/null`, captures stderr through a nonblocking pipe, polls up to 20 seconds, kills timed-out children, and reports errors; `SupportsUserspaceOnly()` and `SupportsPreferSdk()` inspect `ro.build.version.sdk` in sideloaded builds to gate option usage. Risks are platform/version subtleties and a confusing comment mismatch around Android version 36/“35 == Android V”.
