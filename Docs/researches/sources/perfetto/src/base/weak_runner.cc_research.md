# Research: sources/perfetto/src/base/weak_runner.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/weak_runner.cc`
- Purpose: wrapper that posts tasks through a `TaskRunner` but suppresses execution after `WeakRunner` destruction.
- Important symbols/config: `destroyed_` is a shared `bool` flag captured into posted lambdas; both immediate and delayed posts short-circuit if owner is gone.
- Dependencies/integration: depends on `base::TaskRunner`; likely used to avoid use-after-free patterns without requiring full weak-pointer-enabled task runners.
- Risks/study notes: `shared_ptr<bool>` is simple but not synchronized beyond ordinary shared ownership; the design assumes task execution and destruction races are adequately covered by reading/writing a plain `bool` after shared lifetime extension.
