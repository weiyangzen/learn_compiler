# Research: sources/mold/third-party/mimalloc/cmake/JoinPaths.cmake

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/cmake/JoinPaths.cmake`
Small helper defining `join_paths(joined_path first_path_segment ...)`, modeled after Python’s `os.path.join` for non-Windows paths. It resets on absolute segments and skips empty ones. Integration role is path assembly when generating install/pkg-config data. Risk is explicit lack of Windows support, which is acceptable only because use sites appear Unix-style.
