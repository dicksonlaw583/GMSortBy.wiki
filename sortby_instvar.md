# `sortby_instvar`

Return a comparer method that looks at the variable `varname` in instances `a` and `b`.

## Syntax

```gml
sortby_instvar(varname, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `varname` | `String` | The name of the instance variable to sort by |
| `asc` | `Bool` | *Optional: Sort in ascending (true) or descending (false) order. Default: true* |

## Example

```gml
var inst4E = instance_create_depth(40, 50, 0, obj_thing);
var inst3A = instance_create_depth(30, 10, 0, obj_thing);
var inst2B = instance_create_depth(20, 20, 0, obj_thing);
var inst1C = instance_create_depth(10, 30, 0, obj_thing);
var inst5D = instance_create_depth(50, 40, 0, obj_thing);
var array = [
	inst4E,
	inst3A,
	inst2B,
	inst1C,
	inst5D,
];

//Sort ascending by variable "x"
array_sort(array, sortby_instvar("x"));
show_debug_message(array); /*
[
	inst1C,
	inst2B,
	inst3A,
	inst4E,
	inst5D,
]
*/

//Sort descending by variable "y"
array_sort(array, sortby_instvar("y", false));
show_debug_message(array); /*
[
	inst4E,
	inst5D,
	inst1C,
	inst2B,
	inst3A,
]
*/
```

