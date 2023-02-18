# `sortby_path`

Return a comparer method that looks at the value of `a` and `b` after dereferencing the given path. An integer entry denotes an array dereference, and a string entry denotes a struct dereference. Examples:

- `[0]`: Look at `a[0]` and `b[0]`
- `["foo"]`: Look  at `a.foo` and `b.foo`
- `[0, "foo"]`: Look at `a[0].foo` and `b[0].foo`

## Syntax

```gml
sortby_path(path, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `path` | `Array` | The path to visit entries by |
| `asc` | `Bool` | *Optional: Sort in ascending (true) or descending (false) order. Default: true* |

## Example

```gml
var array = [
	[{a: 4}, {b: "E"}],
	[{a: 3}, {b: "A"}],
	[{a: 2}, {b: "B"}],
	[{a: 1}, {b: "C"}],
	[{a: 5}, {b: "D"}],
];

//Sort ascending by 0 > "a"
array_sort(array, sortby_path([0, "a"]));
show_debug_message(array); /*
[
	[{a: 1}, {b: "C"}],
	[{a: 2}, {b: "B"}],
	[{a: 3}, {b: "A"}],
	[{a: 4}, {b: "E"}],
	[{a: 5}, {b: "D"}],
]
*/

//Sort descending by 1 > "b"
array_sort(array, sortby_path([1, "b"], false));
show_debug_message(array); /*
[
	[{a: 4}, {b: "E"}],
	[{a: 5}, {b: "D"}],
	[{a: 1}, {b: "C"}],
	[{a: 2}, {b: "B"}],
	[{a: 3}, {b: "A"}],
]
*/
```

