# Research: sources/lttng-tools/src/common/consumer/consumer-timer.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-timer.hpp`
- Purpose: declares the consumer timer control functions and exposes the channel-monitor pipe accessor/mutator.
- Important symbols/configuration: start/stop pairs for switch/live/monitor/watchdog/memory-reclaim timers, all parameterized by channel plus scheduler and, where needed, sockets.
- Dependencies: includes `consumer.hpp` and the scheduler API.
- Integration role: this is the public timer-management surface used by consumer channel/session lifecycle code.
- Risks: lock/lifecycle expectations are not restated here, so callers need implementation knowledge or external conventions.
- Study notes: pair with `consumer-timer.cpp`; the signatures make the task dependencies visible even though the task classes are elsewhere.
