# Research: sources/mold/third-party/tbb/src/tbb/task.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/task.cpp`
- Purpose: implementations for resumable-task API hooks and thread-local wait-tree/reference helpers.
- Important symbols/config: under `__TBB_RESUMABLE_TASKS`, defines `suspend`, `resume`, `current_suspend_point`, coroutine creation/reuse (`create_coroutine`), `task_dispatcher::{internal_suspend,suspend,resume,do_post_resume_action}`; always defines `notify_waiters` and `get_thread_reference_vertex`.
- Dependencies/integration/risk: depends on `scheduler_common.h`, `arena`, `thread_data`, `task_dispatcher`, `waiters`, and ITT. Integration role is stack switching / post-resume orchestration plus per-thread reference-vertex caching. Risks: resumable path mutates `thread_data` ownership across stack switches, and comments repeatedly warn not to access objects after resume because control may transfer and objects may be destroyed.
