# Research: sources/perfetto/tools/analyze_profiling_sampling_distribution.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/analyze_profiling_sampling_distribution.py`
Purpose: interactive analysis script for allocation-sampling distributions read from stdin. Important logic groups lines into `distributions` and `ground_truth`, uses `scipy.stats.describe`, plots with `seaborn.distplot`, and calls `plt.show()` per key. Dependencies are `scipy`, `seaborn`, and `matplotlib`; input format is rigid: `itr code_location size` with `itr == 'g'` reserved for ground truth. Integration role: developer-side statistical inspection tool, not production build plumbing. Risks: `distplot` is deprecated in modern seaborn, input parsing is fragile, and the script assumes unique iteration ids per code location.
