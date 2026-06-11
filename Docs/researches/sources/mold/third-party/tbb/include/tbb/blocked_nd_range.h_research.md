# Research: sources/mold/third-party/tbb/include/tbb/blocked_nd_range.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/tbb/blocked_nd_range.h`
Compatibility shim that only includes `../oneapi/tbb/blocked_nd_range.h`. No local symbols or logic; integration role is preserving legacy `tbb/...` include paths. Risk/study note: any behavior or ABI comes entirely from the `oneapi/tbb` header.
