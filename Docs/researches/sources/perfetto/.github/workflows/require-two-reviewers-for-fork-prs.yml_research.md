# Research: sources/perfetto/.github/workflows/require-two-reviewers-for-fork-prs.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/require-two-reviewers-for-fork-prs.yml`
- Purpose: policy workflow enforcing two Google-org approvals on fork-origin PRs.
- Key symbols/deps: runs on `pull_request_target`; uses GitHub REST via `curl` and `jq` to inspect latest approvals and public org membership under org `1342004`.
- Integration/risk/study: security-sensitive because it uses `pull_request_target`, but it does not check out PR code; membership check only sees public membership, so private memberships appear as non-members by design.
