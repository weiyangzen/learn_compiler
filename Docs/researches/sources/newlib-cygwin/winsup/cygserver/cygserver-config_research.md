# Research: sources/newlib-cygwin/winsup/cygserver/cygserver-config

## Purpose
`cygserver-config` is an interactive shell utility that prepares a basic Cygserver installation. It creates `/etc/cygserver.conf` from defaults, ensures `/var/log` exists, and optionally installs cygserver as a Windows service through `cygrunsrv`.

## Important APIs/Data Structures
The script uses global variables `SYSCONFDIR=/etc`, `LOCALSTATEDIR=/var`, `auto_answer`, and `service_name`. Its main helper is `request()`, which either honors `--yes`/`--no` automation or loops until the user answers `yes` or `no`.

## Control Flow
Option parsing handles `--debug`, `--yes`, `--no`, and `--name`. The script then detects NT-like Cygwin via `uname`, checks for an existing running service name with `ps`, validates or creates `/etc`, validates or creates `/var/log`, prompts before replacing an existing `cygserver.conf`, copies `/etc/defaults/etc/cygserver.conf` if needed, and sets mode/owner to `664` and `18.544`. On NT, if `cygrunsrv -Q` does not find the service, it prompts and runs `cygrunsrv -I`.

## Dependencies
It depends on a Cygwin shell environment, `uname`, `expr`, `ps`, `grep`, `mkdir`, `cp`, `chmod`, `chown`, `cygrunsrv`, and a default configuration file under `/etc/defaults/etc/cygserver.conf`.

## Integration Points
The generated config feeds the `cygserver` daemon's tunable loader. The optional service registration starts `/usr/sbin/cygserver`, and the log file path aligns with daemon logging expectations.

## Risks
The process-running check is a simple `ps | grep` filter and can produce false matches. The script uses hard-coded numeric owner/group IDs and assumes default skeleton paths exist. Service installation requires administrator rights but detects failures only after invoking `cygrunsrv`.

## Test/Build Signals
Test signals are shell execution with `--yes`, `--no`, and custom `--name` on a Cygwin system. Build integration is packaging/install-time rather than compiler-driven.
