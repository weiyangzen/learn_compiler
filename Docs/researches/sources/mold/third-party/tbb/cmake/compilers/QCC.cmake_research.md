# Research: sources/mold/third-party/tbb/cmake/compilers/QCC.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/QCC.cmake`
QNX/QCC specialization that simply includes `GNU.cmake` then unsets `TBB_COMMON_LINK_LIBS` because `dl` is unavailable. Its role is a minimal portability shim. Risk is that it only fixes one GNU assumption, so other GNU defaults may still be imperfect for QNX.
