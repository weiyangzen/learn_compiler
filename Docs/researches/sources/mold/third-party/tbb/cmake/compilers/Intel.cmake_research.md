# Research: sources/mold/third-party/tbb/cmake/compilers/Intel.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/Intel.cmake`
Adapts settings for classic Intel compilers by delegating to `MSVC.cmake`, `AppleClang.cmake`, or `GNU.cmake` and then layering Intel-specific OpenMP and IPO flags. Non-Apple/non-MSVC builds also add `-static-intel` and 32-bit stack alignment handling. Integration role is a thin policy overlay; the main study point is how much it inherits from the delegated profile.
