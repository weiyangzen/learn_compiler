# Research: sources/llvm-project/mlir/lib/Pass/PassStatistics.cpp

## Purpose
This file implements MLIR pass statistics collection, merging, and reporting in list or nested pipeline display modes.

## Important APIs/data structures
Key pieces are `Pass::Statistic`, local `Statistic`, `OpPassManager::mergeStatisticsInto`, `PassManager::dumpStatistics`, `PassManager::enableStatistics`, and helpers `printResultsAsList`, `printResultsAsPipeline`, and `prepareStatistics`.

## Control Flow
Each `Pass::Statistic` registers itself with its owning pass and avoids LLVM's global statistic registry when stats are enabled. List output recursively walks adaptors, merges statistics by pass name, sorts pass and statistic names, and prints totals. Pipeline output mirrors nested pass-manager structure and prints adaptor/pipeline entries. Before dumping, `prepareStatistics` recursively folds statistics from async executor pass managers back into the main nested managers.

## Dependencies
The file depends on `PassDetail.h`, `PassManager`, LLVM string helpers, and formatting utilities. Collection is guarded by `LLVM_ENABLE_STATS` where needed.

## Integration Points
`PassManager::run` calls `dumpStatistics` after execution when statistics are enabled by API or command-line options. Async pass execution in `Pass.cpp` produces cloned pass-manager statistics that this file merges.

## Risks
Statistics merging assumes corresponding pass structures and statistic lists match exactly. If async executor pipelines diverge from the main pipeline, assertions or incorrect merges can result. When LLVM stats are disabled, output paths mostly become structural with no statistic values.

## Test/build signals
Tests should cover list and pipeline display modes, nested adaptors, async pass execution with merged statistics, deterministic sorting, and multiple instances of the same pass. Build signals depend on `LLVM_ENABLE_STATS` configurations.
