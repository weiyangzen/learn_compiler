# Research: sources/mold/third-party/tbb/src/tbb/mailbox.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/mailbox.h`
- Purpose: lock-free-ish mailbox for cross-thread task proxy delivery.
- Important symbols: `task_proxy`, `mail_outbox`, `mail_inbox`, `internal_pop`, `push`, `extract_task`.
- Dependencies: cache-aligned allocator, small-object pool, `scheduler_common.h`, atomics.
- Integration role: supports task affinity and remote task handoff between arena slots/workers.
- Behavior: `task_proxy::task_and_tag` encodes both pointer and location bits; outbox is a singly linked queue with atomic tail-link exchange; inbox is a thin consumer view.
- Risks: correctness depends on subtle tag transitions and memory ordering; `mail_outbox::construct()` assumes zeroed storage rather than a normal constructor; queue is not generally reusable outside this exact lifecycle.
