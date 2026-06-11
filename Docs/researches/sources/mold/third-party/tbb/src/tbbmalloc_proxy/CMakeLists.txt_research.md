# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/CMakeLists.txt

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/CMakeLists.txt`
Purpose: build script for `tbbmalloc_proxy`, only when `BUILD_SHARED_LIBS` is on. Important configuration: sources `function_replacement.cpp` and `proxy.cpp`, alias target `TBB::tbbmalloc_proxy`, public `TBB_USE_DEBUG`, private `__TBBMALLOCPROXY_BUILD`, Unix linker version-script wiring via `def/${TBB_DEF_FILE_PREFIX}-proxy.def`, and framework properties on Apple. Dependencies: `TBB::tbbmalloc`, `Threads::Threads`, shared TBB compile/link flag variables. Integration role: packages the allocator interposition layer and ensures exported-symbol control matches platform ABI rules. Risks/study notes: proxy is not built for static-only builds; exported-symbol handling differs sharply by platform; GNU-specific warning suppression and Unix linker-script logic are compiler/linker sensitive.
