# Research: sources/mold/third-party/tbb/.github/workflows/labeler.yml

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/.github/workflows/labeler.yml`
Applies labels on `pull_request_target` using `actions/labeler@v5` and `.github/labeler.yml`. It checks out the repository before running the labeler and only needs PR write plus content read permissions. Main risk is the generally sensitive `pull_request_target` event model, though this workflow only performs labeling.
