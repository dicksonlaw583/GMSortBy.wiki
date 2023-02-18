# `sortby_instvars`

Return a comparer method that looks at the given instance variables in instances `a` and `b`.

## Syntax

```gml
sortby_instvars(varnames, [asc])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `varnames` | `Array<String>` | The instance variable names to sort by |
| `asc` | `Bool,Array<Bool>` | *Optional: Sort in ascending (true) or descending (false) order, or a mix of orders. Default: true* |

## Example

```gml
var inst113 = instance_create_depth(10, 10, 3, obj_thing);
var inst125 = instance_create_depth(10, 20, 5, obj_thing);
var inst217 = instance_create_depth(20, 10, 7, obj_thing);
var inst229 = instance_create_depth(20, 20, 9, obj_thing);
var inst3111 = instance_create_depth(30, 10, 11, obj_thing);
var inst3213 = instance_create_depth(30, 20, 13, obj_thing);
var array = [
	inst113,
	inst125,
	inst217,
	inst229,
	inst3111,
	inst3213,
];

//Sort ascending by "x" and "y"
array_sort(array, sortby_instvars(["x", "y"]));

//Sort descending by "x" and "y"
array_sort(array, sortby_instvars(["x", "y"], false));

//Sort ascending by "x", then descending by "y"
array_sort(array, sortby_instvars(["x", "y"], [true, false]));
```

