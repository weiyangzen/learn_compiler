# Research: sources/mold/third-party/tbb/cmake/hwloc_detection.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/hwloc_detection.cmake`
Detects explicit or pkg-config-provided hwloc and maps discovered versions to the correct `tbbbind` library name. It can create imported `HWLOC::hwloc_<version>` targets from cached include/lib paths or fall back to `PkgConfig::HWLOC`. Study note: this is a pure integration bridge for optional binding support, and failure simply leaves hwloc integration absent.
