# `sortby_keys`

Return a comparer method that looks at the given keys in structs `a` and `b`.

## Syntax

```gml
sortby_keys(keys, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `keys` | `Array<String>` | The keys to sort by |
| `asc` | `Bool,Array<Bool>` | *Optional: Sort in ascending (true) or descending (false) order, or a mix of orders. Default: true* |

## Example

```gml
var array = [
	{a: 1, b: 1, c: 3},
	{a: 1, b: 2, c: 5},
	{a: 2, b: 1, c: 7},
	{a: 2, b: 2, c: 9},
	{a: 3, b: 1, c: 11},
	{a: 3, b: 2, c: 13},
];

//Sort ascending by keys "a" and "b"
array_sort(array, sortby_keys(["a", "b"]));
show_debug_message(array); /*
[
	{a: 1, b: 1, c: 3},
	{a: 1, b: 2, c: 5},
	{a: 2, b: 1, c: 7},
	{a: 2, b: 2, c: 9},
	{a: 3, b: 1, c: 11},
	{a: 3, b: 2, c: 13},
]
*/

//Sort descending by keys "a" and "b"
array_sort(array, sortby_keys(["a", "b"], false));
show_debug_message(array); /*
[
	{a: 3, b: 2, c: 13},
	{a: 3, b: 1, c: 11},
	{a: 2, b: 2, c: 9},
	{a: 2, b: 1, c: 7},
	{a: 1, b: 2, c: 5},
	{a: 1, b: 1, c: 3},
]
*/

//Sort ascending by key "a", then descending by key "b"
array_sort(array, sortby_keys(["a", "b"], [true, false]));
show_debug_message(array); /*
[
	{a: 1, b: 2, c: 5},
	{a: 1, b: 1, c: 3},
	{a: 2, b: 2, c: 9},
	{a: 2, b: 1, c: 7},
	{a: 3, b: 2, c: 13},
	{a: 3, b: 1, c: 11},
]
*/
```

