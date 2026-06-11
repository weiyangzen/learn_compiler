# Research: sources/mold/third-party/mimalloc/contrib/vcpkg/portfile.cmake

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/contrib/vcpkg/portfile.cmake`
vcpkg port recipe for fetching, configuring, installing, and fixing up mimalloc. Important configuration is the pinned Git commit/SHA512, feature mapping to CMake options (`secure`, `guarded`, `override`, `optarch`, `optsimd`, etc.), shared/static selection, and post-install patching of `mimalloc.h` in dynamic builds. Integration role is packaging mimalloc for vcpkg consumers with a normalized install layout. Risks are packaging drift and feature skew: `optsimd` is mapped here but is not visible in the provided top-level CMake options, suggesting possible dead or external compatibility plumbing.
