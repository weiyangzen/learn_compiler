# Research: sources/mold/third-party/tbb/src/tbb/threading_control.h

Source group: `group-007408-cecba3983e36`
Grouped report: `Docs/researches/groups/group-007408-cecba3983e36_research.md`

## `sources/mold/third-party/tbb/src/tbb/threading_control.h`
- Purpose: declares the public/internal control surface for TBB thread-resource management and the hidden implementation object that owns backend coordination primitives.
- Important types: `threading_control_impl` exposes worker-limit adjustment, client creation/publication/destruction, thread registration, task-group-state propagation, demand adjustment, and access to `thread_control_monitor`. `threading_control` wraps singleton lifetime, reference accounting, and forwards operational calls to `my_pimpl`.
- Key configuration/state: `threading_control` stores static singleton `g_threading_control`, static `g_threading_control_mutex`, `my_public_ref_count`, and `my_ref_count`. `threading_control_impl` owns cache-aligned pointers to `permit_manager`, `thread_dispatcher`, `thread_request_serializer_proxy`, `cancellation_disseminator`, and `thread_control_monitor`.
- Dependencies visible in includes: TBB mutex/global-control APIs plus local scheduler/runtime pieces such as `threading_control_client.h`, `permit_manager.h`, `pm_client.h`, `thread_dispatcher.h`, `cancellation_disseminator.h`, `thread_request_serializer.h`, `scheduler_common.h`, `main.h`, and `intrusive_list.h`.
- Integration role: this header is the glue point between arenas/clients and the low-level thread provisioning machinery; callers use static lifetime APIs plus per-instance client and demand APIs, while implementation files use the declared friend/static internals.
- Risks and study notes: singleton state is globally shared and lock-protected, so call ordering matters; `client_snapshot` exposes ABA/priority fields, signaling nontrivial concurrent unregister semantics; comments show mutex scope also covers cancellation propagation and arena list mutations, making this class a central contention/control point.
