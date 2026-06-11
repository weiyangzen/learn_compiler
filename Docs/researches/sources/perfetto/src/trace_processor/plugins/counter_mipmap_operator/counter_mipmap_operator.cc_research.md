# Research: sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.cc`
Implements a create-only SQLite virtual table `__intrinsic_counter_mipmap` over `(ts, value)` input, preloading all rows into `State{timestamps, forest}` and answering windowed `{min,max,last}` queries via `GallopingSearch` plus `ImplicitSegmentForest`. Key pieces are `kSchema`, `BestIndex` enforcing all hidden window args, `Filter` building batched window boundaries, and plugin registration through `RegisterSqliteModules`; risk points are eager full-materialization of the source SQL, unchecked `step_ts` semantics in `Filter`, and the expectation that input SQL returns exactly two columns in timestamp order.
