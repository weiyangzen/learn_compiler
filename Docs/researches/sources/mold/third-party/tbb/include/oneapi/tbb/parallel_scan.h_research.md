# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_scan.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_scan.h`
Implements two-phase prefix scan with `pre_scan_tag`/`final_scan_tag`. Main task graph pieces are `start_scan`, `sum_node`, `final_sum`, and `finish_scan`; `lambda_scan_body` wraps lambda-style scan/reverse-join APIs. Depends on task runtime, `partitioner.h`, `blocked_range.h`, `task_group.h`, and profiling hooks. Integration role: constructs a pass-1 tree to accumulate prefixes, then replays final scan using stored partial sums. Risks/study notes: logic around stolen right children creates “right zombie” bodies and switches from final to pre-scan; correctness depends on refcounts, parent release protocol, and body methods `reverse_join`/`assign` having the required semantics.
