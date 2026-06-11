# Research: sources/mold/third-party/tbb/src/tbb/tcm_adaptor.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/tcm_adaptor.h`
- Purpose: declaration of `tcm_adaptor` as a `permit_manager` implementation.
- Important symbols/config: virtual overrides `create_client`, `register_client`, `unregister_and_destroy_client`, `set_active_num_workers`, `adjust_demand`; static bootstrap helpers `initialize`, `is_initialized`, `print_version`; storage `cache_aligned_unique_ptr<tcm_adaptor_impl> my_impl`.
- Dependencies/integration/risk: bridges scheduler/arena permit management to TCM when available. The header is small because most behavior is runtime-loaded in the `.cpp`. Risk: adaptor existence alone does not imply connectivity; callers need `is_initialized`/`is_connected`.
