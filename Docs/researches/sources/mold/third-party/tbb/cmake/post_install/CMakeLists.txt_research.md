# Research: sources/mold/third-party/tbb/cmake/post_install/CMakeLists.txt

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/post_install/CMakeLists.txt`
Optional install-time code-signing hook activated by `TBB_SIGNTOOL`. It glob-recurses installed shared libraries and runs the signing tool via `install(CODE ...)`. Risk is late failure and broad file matching inside the install prefix.
