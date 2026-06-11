# Research: sources/mold/third-party/tbb/cmake/config_generation.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/config_generation.cmake`
Defines `tbb_generate_config()`, which emits `TBBConfig.cmake`, `TBBConfigVersion.cmake`, and platform-specific `tbb.pc` files from install-layout and binary-version inputs. Key variables are OS-specific library prefixes/extensions, Windows DLL/import-lib handling, and optional “subdir” layouts like `gcc4.8` or `vc14`. Integration role is consumer package metadata generation; risk is high template/path sensitivity.
