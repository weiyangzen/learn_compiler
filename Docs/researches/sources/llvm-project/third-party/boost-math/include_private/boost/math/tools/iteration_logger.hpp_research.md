# Research: sources/llvm-project/third-party/boost-math/include_private/boost/math/tools/iteration_logger.hpp

## Purpose
This private header provides a small iteration-count logger for Boost.Math algorithms. It aggregates counts by source file and function and persists them to per-source `.logfile` files when the process exits.

## Important APIs/data structures
`boost::math::detail::logger` owns `std::map<std::pair<std::string, std::string>, unsigned long long> data`, keyed by file and function. `log_iterations(const char* file, const char* function, unsigned long long count)` updates a static `logger`. The macro `BOOST_MATH_LOG_COUNT(count)` records a count using `__FILE__` and `BOOST_CURRENT_FUNCTION`.

## Control flow
Calls to `log_iterations` lazily create one static logger and accumulate counts in memory. At static destruction time, `logger::~logger` iterates over accumulated entries, prints summary information to `std::cout`, reads any existing `<source-file>.logfile`, merges counts per function, and rewrites the logfile.

## Dependencies
The file uses `<map>`, `<string>`, `<utility>`, `<iostream>`, `<iomanip>`, `<fstream>`, and `boost/current_function.hpp`.

## Integration points
Instrumentation code can include this header and call `BOOST_MATH_LOG_COUNT` inside iterative algorithms. The file path used in `__FILE__` directly controls the output logfile name, so build directory and source path conventions influence where files are written.

## Risks
The destructor performs file I/O during static object teardown, which can be hard to reason about and is not thread-safe. The log format is simple line-based text with no locking, so concurrent processes can lose data. Using full `__FILE__` values in filenames may create awkward paths or fail if directories are missing.

## Test/build signals
Signals are compile success with instrumentation enabled, visible `Logging iteration data` messages at process exit, and updated `.logfile` files containing function names and counts. Race conditions or permission failures will show up as missing or stale log data rather than explicit errors.
