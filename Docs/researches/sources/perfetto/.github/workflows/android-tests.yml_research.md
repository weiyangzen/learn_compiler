# Research: sources/perfetto/.github/workflows/android-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/android-tests.yml`
- Purpose: reusable Android CI workflow building Perfetto for Android, running emulator-backed tests, and persisting shared cache.
- Key symbols/deps: sets `PERFETTO_TEST_GN_ARGS` for `target_os="android"`/`target_cpu="arm"` and `ccache`; uses build deps action, GCS cache action, `tools/run_android_emulator`, `tools/gn`, `tools/ninja`, `tools/run_android_test`.
- Integration/risk/study: coupled to self-hosted runners with Android/emulator support; emulator lifecycle is manual and force-killed, so failures before PID creation or emulator instability are likely operational risks.
