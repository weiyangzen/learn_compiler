# Research: sources/rustfmt/tests/source/issue-2111.rs

## Purpose

This file is a rustfmt regression fixture for issue 2111, preserving a previously fragile syntax pattern involving comments, imports, method chains, regression coverage.

## Important APIs and Data Structures

Visible Rust surfaces include imports: `super::{ SCHEMA_VERSIONS, LodaModel, ModelProperties, StringMap, ModelSelector, RequestDescription, MethodDescription, ModelBehaviour, ModelRequestGraph, DelayChoice, Holding, Destinations, ModelEdges, Switch, // ModelMetaData, // Generated, // SecondsString, // DateString, // ModelConfiguration, // ModelRequests, // RestResponse, // RestResponseCode, // UniformHolding }`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on Rust use-tree syntax, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, method chains, regression coverage.

## Risks

Key risks are regressing the historical issue captured by the filename; dropping, moving, or over-wrapping comments; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
