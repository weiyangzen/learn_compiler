# Research: sources/rust/src/tools/publish_toolstate.py

## Purpose
This Python script updates the toolstate repository's `_data/latest.json` from per-platform history files and posts PR comments or GitHub issues when tool/book status changes after an auto merge.

## Important APIs/Data Structures
Global maps `MAINTAINERS`, `LABELS`, and `REPOS` define notification routing. Key functions are `read_current_status`, `gh_url`, `maybe_remove_mention`, `issue`, and `update_latest`. Status data is read from `history/windows.tsv`, `history/linux.tsv`, and `_data/latest.json`.

## Control Flow
The script parses command-line args for commit/message/output path/token, derives PR metadata from an auto-merge commit regex, computes current statuses, updates latest entries, builds a markdown notification message, optionally creates issues for build regressions, writes the changed JSON, writes the message file, and posts a PR comment when a token is present.

## Dependencies
It uses only Python stdlib modules: `sys`, `re`, `os`, `json`, `datetime`, `collections`, `textwrap`, and Python 2/3-compatible `urllib` imports.

## Integration Points
It is called from Rust CI publishing scripts at the end of auto builds and targets GitHub's issues/comments API through `TOOLSTATE_ISSUES_API_URL`.

## Risks
Status ordering relies on string comparison (`test-pass` > `test-fail` > `build-fail`). The broad `except:` around issue creation re-raises unexpected errors after logging. GitHub side effects depend on token permissions and environment-provided API URLs.

## Test/Build Signals
Dry runs print `<Nothing changed>` or the generated message and skip commits without a token. HTTP failures are logged with response bodies before being raised at top level.
