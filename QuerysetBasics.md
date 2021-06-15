
# Queryset Basics

Viewser fetches data using the ViEWS 3 (views cloud) system. In this system,
data is defined in terms of data objects, that are passed to various services.
These data objects are defined in the 
[views schema](https://github.com/prio-data/views_schema) package. 
The models are also exposed via the `viewser.models` module.

The `Queryset` is the highest abstraction used by views, and is defined as a
collection of ordered lists of operations, that when performed produce a
dataset. The Queryset is also associated with various metadata for easy
retrieval, and is named. In addition, each queryset is associated with a level
of analysis, which determines which level raw data is retrieved at, and which
transforms are available.

The queryset's `operations` attribute is a set of ordered lists, containing
`Operation` objects. For convenience, viewser exposes the `TransformOperation`
and `DatabaseOperation` objects, that are associated with the proper
namespaces.

An operation list represents a series of operations that are performed to
produce a column. The operations in the list are performed from the end,
meaning that the last operation is performed first, then the next-to-last, and
so on. Each list of operations must end with a "terminal operation", that takes
no data, and yields a dataset. A database retrieval operation is such an
operation. The rest of the operations must take a dataset and return a dataset,
in addition to parameterization.

An example of a queryset containing one list of operations:

```
from viewser.models import Queryset, TransformOperation, DatabaseOperation
my_queryset = Queryset(
   name = "my_queryset",
   loa = "country_month",
   themes = ["testing", "delete_me"],
   description = """
      A demonstration of a queryset, containing a single column.
   """,
   operations = [
      [
         TransformOperation(name = "ops.gte",arguments = ["25"]),
         DatabaseOperation(name = "priogrid_month.ged_best_ns",arguments = ["sum"])
      ]
   ]
)
```

This queryset, when posted to ViEWS 3 and subsequently retrieved, would produce
a dataset with a single column, containing values for the database column
`ged_best_ns`, transformed by the function `ops.gte` with the parameter `"25"`.
This would result in a dummy-transformed column of monthly conflict death sums,
with a threshold of 25.

## Operations

The operations attribute of a `Queryset` is a list of lists, containing
instances of the `Operation` class and/or its subclasses. Conceptually, each
list of operations is a graph, which is performed sequentially by the system to
produce data for a dataset column.

For example , the list of operations:
```
[
   TransformOperation(name = "ops.gte", arguments = ["25"]),
   DatabaseOperation(name = "priogrid_month.ged_best_ns", arguments = ["sum"])
]
```

Translates to:
```

 ┌──────────────────────────┐
 │      Fetch sum of        │
 │priogrid_month.ged_best_ns│
 │    from the database.    │
 └──────────────────────────┘
              │
              ▼
 ┌──────────────────────────┐
 │Transform the values using│
 │the ops.gte function, with│
 │   the argument ["25"]    │
 └──────────────────────────┘

```

Note the bottom-to-top application order.

The power of ViEWS 3 lies in the fact that you can compose an arbitrary number
of such operations together, by successively adding them to the top of the list
of operations. Almost any kind of transform can be described in terms of
successively applied functions (a composition). 
