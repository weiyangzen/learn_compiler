# Research: sources/systemtap/stapdyn/mutator.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/mutator.h`
- Declares the `mutator` orchestration class around `BPatch`, local module ABI access, discovered targets, tracked `mutatee`s, and callback entrypoints.
- Core stored state includes `module`, `module_name`, `modoptions`, `module_shmem`, `targets`, `mutatees`, `target_mutatee`, signal set, and cached `enter_dyninst_utrace_probe`.
- Public methods expose lifecycle (`load`, `run`, `exit_status`), target creation/attach, and Dyninst callback handlers.
- Important dependency: includes runtime Dyninst module ABI header `../runtime/dyninst/stapdyn.h`, so class layout depends on exported probe entrypoints.
- Risk: the header declares `bool attach_process(BPatch_process* process);` but the provided implementation only defines `attach_process(pid_t)`, which is an API/definition mismatch worth verifying elsewhere in the tree.
- Study note: this header is the best quick map of the stapdyn control plane.
