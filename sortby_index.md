# `sortby_index`

Return a comparer method that looks at `a[index]` and `b[index]`.

## Syntax

```gml
sortby_index(index, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `index` | `Real` | The index position to sort by |
| `asc` | `Bool` | *Optional: Sort in ascending (true) or descending (false) order. Default: true* |

## Example

```gml
var array = [
	[4, "E"],
	[3, "A"],
	[2, "B"],
	[1, "C"],
	[5, "D"],
];

//Sort ascending by column 0
array_sort(array, sortby_index(0));
show_debug_message(array); /*
[
	[1, "C"],
	[2, "B"],
	[3, "A"],
	[4, "E"],
	[5, "D"]
]
*/

//Sort descending by column 1
array_sort(array, sortby_index(1, false));
show_debug_message(array); /*
[
	[4, "E"],
	[5, "D"],
	[1, "C"],
	[2, "B"],
	[3, "A"]
]
*/
```

