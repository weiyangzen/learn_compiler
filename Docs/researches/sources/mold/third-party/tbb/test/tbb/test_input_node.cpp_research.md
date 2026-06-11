# Research: sources/mold/third-party/tbb/test/tbb/test_input_node.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_input_node.cpp`
- Purpose: tests `tbb::flow::input_node` push, push-pull interaction with accepting/rejecting successors, copy construction, reset semantics, follows/precedes preview API, and body/output concept constraints.
- Important symbols/configuration: custom `test_push_receiver`, `my_input_body`, `function_body`; `test_single_dest` checks delivery counts; `test_reset` distinguishes `reset()` from `reset(rf_reset_bodies)` for active vs inactive sources; `N=1000`.
- Dependencies: flow-graph headers and test utilities/assert/concepts helpers.
- Integration role: documents and guards the unusual lifecycle of `input_node`, especially its explicit `activate()` model and body-state reuse/reset rules.
- Risks: reset behavior is subtle and easy to misunderstand; tests depend on body state persisting unless `rf_reset_bodies` is used; copy semantics are exercised but only at a basic behavioral level.
- Study notes: the most important takeaway is that plain `reset()` does not rewind the body state, while `rf_reset_bodies` does; the file’s assertions make that distinction concrete.
