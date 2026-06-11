# Research: sources/mold/third-party/tbb/test/common/node_handling_support.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/node_handling_support.h`
Reusable conformance harness for associative container node-handle APIs and merge behavior. It checks node-handle traits, getters/setters, swap/move behavior, `insert` overloads, `unsafe_extract`, merge permutations between unique/multi containers, and concurrent `merge` from many source tables. It depends on externally supplied traits/adapters (`AllowMultimapping`, `Value`) and `utils::NativeParallelFor`; the main study point is that it targets C++17 node-handle semantics abstractly, but assumes containers expose nonstandard `unsafe_extract`.
