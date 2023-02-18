# `sortby_indices`

Return a comparer method that looks at the given index positions in arrays `a` and `b`.

## Syntax

```gml
sortby_index(indices, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `indices` | `Array<Real>` | The index positions to sort by |
| `asc` | `Bool,Array<Bool>` | *Optional: Sort in ascending (true) or descending (false) order, or a mix of orders. Default: true* |

## Example

```gml
var array = [
	[1, 1, 3],
	[1, 2, 5],
	[2, 1, 7],
	[2, 2, 9],
	[3, 1, 11],
	[3, 2, 13],
];

//Sort descending by column 0, then column 1
array_sort(array, sortby_indices([0, 1], false));
show_debug_message(array); /*
[
	[3, 2, 13],
	[3, 1, 11],
	[2, 2, 9],
	[2, 1, 7],
	[1, 2, 5],
	[1, 1, 3]
]
*/

//Sort ascending by column 0, then descending by column 1
array_sort(array, sortby_indices([0, 1], [true, false]));
show_debug_message(array); /*
[
	[1, 2, 5],
	[1, 1, 3],
	[2, 2, 9],
	[2, 1, 7],
	[3, 2, 13],
	[3, 1, 11]
]
*/
```

