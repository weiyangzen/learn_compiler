# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/bndbox.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/bndbox.hpp`
Defines the `bndbox` container layout: object header fields, `min/max`, and enclosed `objlist`. Private declarations expose bbox/intersect/free only when `BNDBOX_PRIVATE` is set. Integration role is structural compatibility with the generic `object` dispatch model. Study note: `bndbox` deliberately carries a `texture *tex` even though it is mostly a grouping node.
