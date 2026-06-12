# Research: sources/rust/src/bootstrap/src/core/config/toml/change_id.rs

## Purpose
This file parses the top-level `change-id` compatibility marker in `bootstrap.toml`. It allows bootstrap to detect whether a user's config may be stale after recent configuration changes.

## Important APIs/Data Structures
- `ChangeId` has `Ignore` and numeric `Id(usize)` variants.
- `ChangeIdWrapper` exists so `change-id` can be deserialized even when full `TomlConfig` parsing fails due to unknown or invalid fields.
- `deserialize_change_id` accepts the string `"ignore"` or an integer; all other TOML values produce a custom serde error.

## Control Flow
`TomlConfig` flattens `ChangeIdWrapper`, so normal parsing obtains the field with the rest of the config. On parse failure, `Config::get_toml_inner` tries to deserialize just `ChangeIdWrapper` from the same TOML value and may print recent config change guidance if an ID is available.

## Dependencies
The file depends on `serde`, `serde_derive`, and `toml::Value`.

## Integration Points
`toml/mod.rs` imports `ChangeId` and `ChangeIdWrapper`, includes the wrapper in `TomlConfig`, and uses it in error reporting. `config/tests.rs` checks that `change-id` can still be read when another unknown key exists.

## Risks
Integer conversion uses `i as usize`; negative TOML integers would wrap if accepted by `toml::Value::Integer`. If stricter validation is desired, this deserializer is the point to change. The wrapper is tightly coupled to `TomlConfig`'s `deny_unknown_fields` behavior.

## Test/Build Signals
`parse_change_id_with_unknown_field` verifies the wrapper path. `override_toml` also checks that `--set=change-id=1` reaches the final config.
