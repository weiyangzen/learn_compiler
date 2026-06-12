# Research: sources/rust/library/portable-simd/.github/ISSUE_TEMPLATE/config.yml

## Purpose
This GitHub issue-template configuration controls where users are directed when opening portable-simd issues. It keeps blank issues enabled but routes intrinsic-support and internal-compiler-error reports to the repositories that own those concerns.

## Important APIs/Data Structures
The YAML keys are `blank_issues_enabled: true` and `contact_links`. The contact links define display names, URLs, and explanatory `about` text for `rust-lang/stdarch` intrinsic issues and `rust-lang/rust` ICE reports.

## Control Flow
GitHub reads this file when rendering the new-issue page. If a user chooses one of the contact links, they leave this repository's issue template flow and are directed to the linked repository.

## Dependencies
The file depends only on GitHub's issue-template schema and the continued availability of the linked upstream repositories.

## Integration Points
It integrates with GitHub Issues rather than Rust code. Its routing policy supports the repository boundary between portable SIMD APIs, vendor intrinsic support in `core::arch`, and compiler crashes in rustc.

## Risks
Incorrect URLs would misdirect user reports. Enabling blank issues can invite low-structure bug reports, but the comments indicate that disabling blank issues only hides a small link and does not strictly prevent untemplated reports.

## Test/Build Signals
There is no cargo build signal. The practical validation is GitHub rendering the issue page correctly and users filing intrinsic or ICE reports in the intended repositories.
