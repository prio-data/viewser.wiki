
# Queryset Basics

The `viewser` package has a small, concise API that aims to provide viewsers
with a nice "language" for defining data which is both easy to write and easy
to read.

The package exposes two top-level imports that are all you need to define,
publish and retrieve data:

```
from viewser import Queryset, Column
```

These classes are used to write _queryset definitions_. For an in-depth
introduction to querysets, see the 
[introduction](Introduction#Querysets and operations). 

Querysets are defined in python code, which can be run in scripts or notebook
cells. For example, in a notebook write the following code after importing
`Queryset` and `Column` from the `viewser` package:

```
queryset = (Queryset("example_queryset","country_month")
      .with_column(Column("ged_raw","priogrid_month","ged_best_ns")
         .aggregate("sum")
         )
      )
```

This queryset, when posted to ViEWS 3 and subsequently retrieved, would produce
a dataset with a single column, containing values for the database column
`ged_best_ns`, transformed by the function `ops.gte` with the parameter `"25"`.
This would result in a dummy-transformed column of monthly conflict death sums,
with a threshold of 25.

## Operations

Querysets are composed of columns coupled with metadata. Together, these
definitions tell a remote query engine how to fetch data and run
transformations to produce a given dataset. As you can see above, a definition
starts by creating a queryset object, which takes two parameters:

```
Queryset(name: str, at: str)
```

The "name" parameter should be a unique, indicative string which you can share
to help others retrieve the same data. The "at" parameter must be one of the
available levels of analysis, for example "priogrid_month" or "country_month".

To add data to a Queryset, you call the `with_column` method and pass it a
`Column` object.  These are instantiated with the following arguments:

```
Column(name: str, from_table: str, from_column: str)
```

The `name` parameter should be a descriptive string which will be used to name
the column in the resulting dataset.  The `from_table` and `from_column`
parameters are used to indicate which database column the queryset column
should be based on. In the above example, the column is based on the
`priogrid_month.ged_best_ns` column by passing `"priogrid_month"` to
`from_table` and `"ged_best_ns"` as `from_column`.

This basic example queryset already shows a useful feature of ViEWS 3:
Cross-level casting. Here, we fetch data which is originally defined at the
`priogrid_month` level, at the `country_month` level. This makes it necessary
to aggregate the data by applying an aggregation function such as `sum`, `max`
or `avg`. As shown, this is done by calling the
`column.aggregate(function_name)` method, which returns a new `Column` instance
that can be defined further.

Let's go one step further, demonstrating ViEWS 3's most powerful feature: Data
transformations. Columns are transformed by calling a transform method, like so:

```
column.transform.{namespace}.{name}(*args)
```

For example, expanding on the previous queryset, we add gte (greater than or
equal) dummy-transformed ged column by adding a transform to the column, like
so:

```
queryset = (queryset
   .with_column(Column("ged_gte_25","priogrid_month","ged_best_ns")
      .aggregate("sum")
      .transform.bool.gte(25)
   )
```

Transforms can be chained in arbitrarily long series of operations. With a
large array of useful transformations available, this is a powerful toolbox for
defining many kinds of useful columns for doing modelling or visualization.

## Publishing and fetching

`Queryset` objects are not data, but can be used to make the ViEWS 3 compile
data for you.  For the user, doing this is very simple. You just run the
following:

```
data = queryset.publish().fetch()
```

The data variable now contains a `pandas.DataFrame` object with columns
corresponding to the definitions made when creating `queryset`.

## Inspection

The `viewser` cli can be used to inspect the current state of the database and
transform engine, which is helpful when writing querysets. For example, to see
which database tables are available to query, run this command from your
command line:

```
viewser tables list
```

A table can be inspected, showing the available columns, by running this
command (substituting `TABLE_NAME` with the name of a table): 

```
viewser tables show $TABLE_NAME
```

Similarly, transforms can also be listed and inspected, by running these commands:

```
viewser transforms list
```

```
viewser transforms show $TRANSFORM_NAME 
```

Inspecting transforms is particularly useful, because you get information about
what arguments are accepted by the transform, and which LOAs the transform is
applicable to.

## Next steps

This tutorial has taught you how to write and download a queryset, the core
functionality of ViEWS 3. Hopefully, the simple steps shown here have hinted to
the creative potential that lies in combining data retrieval operations and
transforms to create complex data useful for training models.

For tips on how to work with ViEWS 3, see the [usage tips](UsageTips) page.
