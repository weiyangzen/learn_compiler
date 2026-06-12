# Research: sources/rust/src/ci/scripts/enable-docker-ipv6.sh

## Purpose
This script enables IPv6 in Docker on Linux CI runners so Rust standard library tests that require IPv6 can pass inside containers.

## Important APIs/Data Structures
It writes `/etc/docker/daemon.json` with `{"ipv6":true,"fixed-cidr-v6":"fd9a:8454:6789:13f7::/64"}`.

## Control Flow
After sourcing platform helpers, it checks `isLinux`, creates `/etc/docker`, writes the daemon configuration through `sudo tee`, and restarts Docker.

## Dependencies
It depends on Linux, sudo, Docker service management, and permission to modify Docker daemon config.

## Integration Points
Linux Docker-based CI jobs benefit from IPv6 availability in containers used by Rust tests.

## Risks
Restarting Docker can disrupt already-running containers if called too late. The fixed IPv6 CIDR must not conflict with runner networking.

## Test/Build Signals
Signals include successful Docker restart and passing IPv6-dependent standard library tests.
