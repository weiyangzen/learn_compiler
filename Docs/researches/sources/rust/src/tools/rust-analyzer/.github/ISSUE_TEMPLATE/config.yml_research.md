# Research: sources/rust/src/tools/rust-analyzer/.github/ISSUE_TEMPLATE/config.yml

## Purpose
This GitHub issue-template configuration controls issue template chooser behavior for rust-analyzer.

## Important APIs/Data Structures
The YAML file uses GitHub's `blank_issues_enabled` and related template configuration keys.

## Control Flow
GitHub reads this file when users open a new issue and configures the issue creation UI.

## Dependencies
It depends on GitHub's issue template schema.

## Integration Points
It affects contributor workflow for rust-analyzer issues but is not part of build/test execution.

## Risks
Restrictive template settings can block useful reports; permissive settings can increase triage noise.

## Test/Build Signals
There is no build signal. Validation is through GitHub's issue UI behavior.
