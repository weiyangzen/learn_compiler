# Research: sources/llvm-project/llvm/utils/release/merge-request.sh

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/merge-request.sh`
- Purpose: files Bugzilla merge requests for release-branch cherry-picks based on old revision numbers and a stable-release metabug.
- Key symbols/config: `-stable-version` selects a hardcoded `release_metabug`; repeated `-r` builds `rev_string`; `BUGZILLA_CMD` wraps the CLI; the final bug body includes the selected revisions and links to `reviews.llvm.org/rL...`.
- Dependencies / risks / study notes: tightly coupled to legacy LLVM infrastructure: `bugs.llvm.org`, SVN revision IDs, and `svn log`; hardcoded versions stop at `9.0`; `-project` is parsed but unused in the visible script; this looks historically useful but operationally stale.
