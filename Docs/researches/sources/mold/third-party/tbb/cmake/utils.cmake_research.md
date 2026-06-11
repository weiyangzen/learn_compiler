# Research: sources/mold/third-party/tbb/cmake/utils.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/utils.cmake`
Shared helper macros. `tbb_remove_compile_flag` edits directory compile options and `CMAKE_CXX_FLAGS`, `tbb_install_target` centralizes install rules for shared/static/PDB/framework outputs, and `tbb_handle_ipo` turns on CMake IPO property or manual LTO flags. Risk is textual flag removal, which can be imprecise.
