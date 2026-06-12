# Research: sources/rust/src/ci/docker/host-x86_64/dist-x86_64-netbsd/build-netbsd-toolchain.sh

## Purpose

This script builds the x86_64 NetBSD cross toolchain and sysroot used by Rust CI distribution jobs.

## Important APIs and Data Structures

Important shell helpers include `hide_output` and `download`; outputs include `/x-tools/x86_64-unknown-netbsd/sysroot`, cross compiler wrappers, and NetBSD userland/header content.

## Control Flow

The script downloads NetBSD source/binary sets, creates the sysroot, builds or installs cross tools, writes wrapper scripts for gcc/g++, and arranges paths so later Rust builds can link NetBSD targets.

## Dependencies

It depends on bash, curl/download tools, tar archives from NetBSD mirrors, build tools in the image, and filesystem paths under `/x-tools`.

## Integration Points

The `dist-x86_64-netbsd` Docker image invokes it before bootstrap builds NetBSD std/dist artifacts.

## Risks

NetBSD archive URLs, versions, and tool output paths are fragile. Wrapper scripts must preserve sysroot flags. Hidden output can make failures harder to diagnose unless errors surface clearly.

## Test and Build Signals

Signals are successful Docker image build, working cross compiler wrappers, populated sysroot, and Rust NetBSD target builds linking successfully.
