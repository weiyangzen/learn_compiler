# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/ResultAggregatorTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/ResultAggregatorTest.cpp`
- Tests aggregator selection by `Benchmark::RepetitionModeE` and how aggregation rewrites measurement fields.
- Important symbols: `ResultAggregator::CreateAggregator`, `AggregateResults`, and repetition modes `Duplicate`, `AggregateMin`, `MiddleHalfLoop`.
- Study note: the “middle half” test uses differing `MinInstructions`, so it documents that aggregation is based on normalized values, not raw values alone.
