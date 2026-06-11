# Research: sources/mold/third-party/tbb/cmake/compilers/MSVC.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/compilers/MSVC.cmake`
Windows/MSVC policy file that strips preexisting `/W[0-4]`, sets `/W4` and optional `/WX`, adds stack/DEP/ASLR/SAFESEH/CFG controls, handles Windows Store/UWD builds, enables file trimming, and chooses IPO mode for MSVC vs Clang-like frontends. It is the central Windows hardening/configuration surface. Risks are global flag rewriting and many specialized branches that mutate default libraries and platform identity.
