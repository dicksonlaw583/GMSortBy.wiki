# `sortby_key`

Return a comparer method that looks at `a[$ key]` and `b[$ key]`.

## Syntax

```gml
sortby_key(key, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `key` | `String` | The key to sort by |
| `asc` | `Bool` | *Optional: Sort in ascending (true) or descending (false) order. Default: true* |

## Example

```gml
var array = [
	{a: 4, b: "E"},
	{a: 3, b: "A"},
	{a: 2, b: "B"},
	{a: 1, b: "C"},
	{a: 5, b: "D"},
];

//Sort ascending by key "a"
array_sort(array, sortby_key("a"));
show_debug_message(array); /*
[
	{a: 1, b: "C"},
	{a: 2, b: "B"},
	{a: 3, b: "A"},
	{a: 4, b: "E"},
	{a: 5, b: "D"}
]
*/

//Sort descending by key "b"
array_sort(array, sortby_key("b", false));
show_debug_message(array); /*
[
	{a: 4, b: "E"},
	{a: 5, b: "D"},
	{a: 1, b: "C"},
	{a: 2, b: "B"},
	{a: 3, b: "A"}
]
*/
```

