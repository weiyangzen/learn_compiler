# Research: sources/perfetto/ui/src/components/details/slice_args.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/slice_args.ts`
Specializes generic arg rendering for slices by adding menu actions. `renderSliceArguments()` injects “find slices with same arg value” and “visualize argument values” commands that call into `extensions` and construct SQL filters against `args`/`slice`. Risks are mostly SQL/filter coupling and dependence on legacy extension hooks.
