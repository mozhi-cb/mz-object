# mz_object

Map/object utilities for Mozhi: dotted-path access (`a.b.c`), immutable-style
path updates, recursive merges, key selection, pair conversion, defaults, deep
clones, and value mapping. Every public function validates its arguments first
and returns a structured error map
(`{ok: false, error: "<fn>: <message>"}`) on invalid input instead of
aborting the program.

## Install

```
mz i github:mozhi-cb/mz-object@v1.0.0
```

## Quick start

```mozhi
import mz_object

let user = {name: "Ada", addr: {city: "London"}}
echo(mz_object.get_path(user, "addr.city"))            # London
let next = mz_object.set_path(user, "addr.country", "UK")
echo(next.addr.country)                                # UK
echo(mz_object.has_path(user, "addr.zip"))             # false
```

## API

All functions live in the `mz_object` namespace. Invalid arguments produce
`{ok: false, error: "..."}`; the description below lists the success return.
`merge`, `set_path`, `clone_map`, `pick`, `omit` and `defaults` never mutate
their inputs — they return new maps.

### get_path(obj, path)
Resolve a dotted path like `"a.b.c"` through nested maps and return the value.
Errors (with `{ok: false, error: ...}`) if `obj` is not a map, `path` is not a
string, the path is empty or contains an empty segment, a key is missing, or
an intermediate value is not a map.
`mz_object.get_path({a: {b: 1}}, "a.b")` → `1`.

### set_path(obj, path, v)
Return a new map with `v` set at the dotted `path`. Missing or non-map
intermediates are replaced with fresh maps; sibling keys are preserved and the
input is not mutated. Errors if `obj` is not a map, `path` is not a string,
or the path is empty/has an empty segment.
`mz_object.set_path({}, "a.b", 1)` → `{a: {b: 1}}`.

### has_path(obj, path)
Return `true` when the dotted `path` resolves inside `obj`, otherwise `false`.
Errors if `obj` is not a map, `path` is not a string, or the path is empty/has
an empty segment. `mz_object.has_path({a: {b: 1}}, "a.b")` → `true`.

### merge(a, b)
Recursively merge `b` into `a` and return a new map: nested maps merge key by
key, scalars and arrays from `b` replace those in `a` (`b` wins). Errors if
`a` or `b` is not a map.
`mz_object.merge({a: {x: 1}}, {a: {y: 2}})` → `{a: {x: 1, y: 2}}`.

### pick(obj, keys_arr)
Return a new map containing only the keys listed in `keys_arr` that exist in
`obj`, in the requested order; missing keys are skipped. Errors if `obj` is
not a map, `keys_arr` is not an array, or a key is not a string.
`mz_object.pick({a: 1, b: 2}, ["b"])` → `{b: 2}`.

### omit(obj, keys_arr)
Return a new map with the keys listed in `keys_arr` removed (missing keys are
ignored). Errors if `obj` is not a map, `keys_arr` is not an array, or a key
is not a string. `mz_object.omit({a: 1, b: 2}, ["b"])` → `{a: 1}`.

### invert(map)
Return a new map with keys and values swapped. All values must be strings
(map keys are strings only). Errors if `map` is not a map or any value is not
a string. `mz_object.invert({a: "1"})` → `{"1": "a"}`.

### to_pairs(map)
Return an array of `[key, value]` pairs in key order. Errors if `map` is not
a map. `mz_object.to_pairs({a: 1})` → `[["a", 1]]`.

### from_pairs(arr)
Return a map built from an array of `[key, value]` pairs (each pair an array
of exactly 2 elements with a string key). Errors if `arr` is not an array, a
pair is not an array of length 2, or a key is not a string.
`mz_object.from_pairs([["a", 1]])` → `{a: 1}`.

### defaults(obj, defaults_map)
Return a new map starting from `defaults_map` with every key of `obj` applied
on top (`obj` wins for shared keys; shallow). Errors if `obj` or
`defaults_map` is not a map.
`mz_object.defaults({a: 1}, {b: 2})` → `{a: 1, b: 2}`.

### clone_map(obj)
Return a deep copy of `obj` via recursion: nested maps are cloned, arrays are
copied with map elements cloned, scalars copied by value. Errors if `obj` is
not a map. `mz_object.clone_map({a: {b: 1}})` → a new, structurally equal map.

### map_values(obj, f)
Return a new map with each value replaced by `f(value)` (f takes one
argument). Errors if `obj` is not a map or `f` is not a function.
`mz_object.map_values({a: 1}, fn(x) { return x * 2 })` → `{a: 2}`.

## Testing

```
cd mz_object
mz test
```

## License

MIT — see [LICENSE](LICENSE).
