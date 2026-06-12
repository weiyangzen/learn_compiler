# Research: sources/nasm/travis/nasm-t.py

## Purpose
Python test harness for NASM Travis-style JSON test descriptors. It lists, creates, runs, and updates assembler regression tests.

## Important APIs/Data Structures
CLI supports global --directory and --nasm plus subcommands list, new, run, and update. Important functions include read_json/read_desc/prepare_desc, expand_templates, collect_test_desc_from_dir, prepare_run_opts, exec_nasm, test_run, test_update, hexdump, show_diff, and cmp_std. Descriptor fields include description, id, ref, format, source, option, target, output, stdout, stderr, filter, error, update, disable, and environ.

## Control Flow
The harness parses JSON descriptors, expands ref templates, prepares private descriptor metadata, invokes nasm with NASMENV=--reproducible, captures stdout/stderr, compares target files or filtered streams, and reports PASS/FAIL/SKIP/UPDATED. New mode creates placeholder asm/json descriptors.

## Dependencies
Depends on Python 3 standard modules subprocess, argparse, difflib, filecmp, fnmatch, json, sys, re, and os, plus a NASM executable and descriptor/reference files.

## Integration Points
Primary integration point for sources/nasm/travis/test/*.json descriptors and their assembly files. It bridges repository fixtures to executable NASM regression runs.

## Risks
Output capture is capped at 4 MiB. Option strings are split on spaces without shell-like quoting. File comparisons assume generated outputs are in descriptor directories.

## Test/Build Signals
Signals are printed test status lines, process exit code 0/1/2, hexdump diffs for binary mismatches, and updated reference files under update mode.
