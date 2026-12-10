# Changelog

## 1.0.0 - 2026-12-10

### Added
- Initial release with 12 map/object utilities: `get_path`, `set_path`,
  `has_path`, `merge`, `pick`, `omit`, `invert`, `to_pairs`, `from_pairs`,
  `defaults`, `clone_map`, `map_values`.
- Recursive nested-map merge and deep clone; non-mutating update semantics.
- Structured `{ok: false, error: "..."}` error maps for every invalid input.
- Deterministic test suite and a runnable example under `examples/`.
