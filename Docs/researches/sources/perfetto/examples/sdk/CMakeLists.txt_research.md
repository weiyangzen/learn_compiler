# Research: sources/perfetto/examples/sdk/CMakeLists.txt

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/CMakeLists.txt`
Standalone CMake build for the SDK examples, explicitly compiling `../../sdk/perfetto.cc` into a static `perfetto` library and linking several example executables. It contains the platform portability knobs: `Threads`, Android `log`, Windows `ws2_32`, `/bigobj`, `WIN32_LEAN_AND_MEAN`, `NOMINMAX`, and `/permissive-`. Integration role is to prove the amalgamated SDK build path outside GN; risk/study point is that its target set differs from GN and assumes the SDK amalgamation layout.
