# Research: sources/rust/src/ci/citool/src/github.rs

## Purpose

This module resolves GitHub Actions job IDs and summary URLs for metrics reports by querying the GitHub workflow jobs API and caching results per workflow run.

## Important APIs and Data Structures

Important types are `GitHubClient`, `WorkflowRunJobsResponse`, `GitHubJob`, and `JobInfoResolver`. Key APIs are `JobInfoResolver::new`, `get_job_summary_link`, and internal `get_job_id`; `GitHubClient::get_workflow_run_jobs` performs the HTTP call.

## Control Flow

When a report needs a job link, the resolver reads CI metadata from metrics, checks its workflow-run cache, downloads up to 100 jobs from the GitHub API if needed, strips CI run-type prefixes from job names, stores the jobs, and formats a summary anchor URL for the matching job ID.

## Dependencies

It depends on `ureq`, GitHub REST API headers/version, `build_helper::metrics::CiMetadata`/`JsonRoot`, and metrics containing `repository` and `workflow_run_id`.

## Integration Points

Analysis reports use this to turn job names into clickable GitHub Actions summary links. It bridges rustc CI artifact metrics to the live GitHub workflow UI.

## Risks

The code assumes at most 100 jobs because pagination is not followed. API rate limits, missing metadata, renamed job prefixes, or changed GitHub summary anchor formats can degrade links to plain job names.

## Test and Build Signals

Signals are reports containing working GitHub Actions links, cache reuse across multiple job lookups, and graceful fallback with stderr diagnostics when the API cannot be reached.
