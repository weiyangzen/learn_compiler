# Research: sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Game_of_life.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Game_of_life.cpp`
Purpose: main program plus `Board` method implementations and simple CLI parsing. Important symbols/config: global `low/high/execution_time`, `PrintUsage`, `ParseCommandLine`, fixed board size `300x300`, serial run followed by parallel runs over requested thread counts. Dependencies/integration: uses common default-thread helper and the evolution classes. Risks/study notes: CLI parsing is ad hoc and accepts only either no args or exactly `M[:N] -t seconds`; `if (std::string("-t") != argv[argc - 2]) high = strtol(...)` looks suspicious and partially ignores malformed layouts; random seeding uses `time(nullptr)`.
