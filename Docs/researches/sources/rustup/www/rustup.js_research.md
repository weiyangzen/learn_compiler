# Research: sources/rustup/www/rustup.js

## Purpose
This script drives rustup website install instructions. It detects the visitor platform, shows the matching install panel, supports a hidden platform-cycling test control, populates browser diagnostic fields, and copies the Unix install command to the clipboard.

## Important APIs/data structures
Global state includes `platforms`, `platform_override`, and `rustup_install_command`. Important functions include `detect_platform`, `vis`, `adjust_for_platform`, `adjust_platform_specific_instrs`, `cycle_platform`, `set_up_cycle_button`, `go_to_default_platform`, `set_up_copy_button_clicks`, and `process_copy_button_click`.

## Control flow
An async immediately-invoked function adjusts the page for the detected platform, installs click handlers, and fills bug-report values. Platform detection checks `navigator.platform`, `navigator.userAgent`, `navigator.userAgentData`, `appVersion`, and `oscpu`, then toggles `display-*` CSS classes.

## Dependencies
It depends on browser DOM APIs, Clipboard API support, expected element IDs/classes, and a CSS convention for `display-block`, `display-inline`, and `display-none`.

## Integration points
The comment states changes must also be made on rust-www. The script integrates with install instruction markup for default, unknown, Windows, ARM Windows, and Unix variants.

## Risks
Platform detection is browser- and privacy-feature sensitive. Clipboard writes require secure context and permission. Missing DOM IDs would throw when `vis` or text updates receive null elements.

## Test/build signals
Signals are browser behavior and website tests/manual checks: correct panel visibility, copy status opacity changes, hidden test cycling after typing `test`, and populated navigator diagnostics.
