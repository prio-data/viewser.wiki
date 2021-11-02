
# Data conventions

ViEWS 3 relies on conventions to ensure that data is accepted by various
packages. These conventions are also used internally in the ViEWS 3 cloud,
making it easier for developers familiar with using ViEWS 3 packages to develop
the ViEWS 3 cloud system.

## Time-unit indexed pandas dataframes

The main data format used both internally and externally by the ViEWS team is
the doubly-indexed pandas data frame. The index is ordered by TIME-UNIT,
meaning that the first indexing dimension denotes time units like days, months
or years, and the second indexing dimension denotes units like grid-cells or
countries.

```

 month_id   country_id │ variable_a │ variable_b │ variable_c
 ──────────────────────┼────────────┼────────────┼────────────
 0          100        │ 0.1        │ a          │ 1
 1          100        │ 0.1        │ a          │ 2
 2          100        │ 0.2        │ b          │ 5
 3          100        │ 0.2        │ b          │ 3
 4          100        │ 0.3        │ a          │ 2
 5          100        │ 0.3        │ b          │ 3
 6          100        │ 0.4        │ c          │ 2

                       ...
```

Data with this indexing scheme is returned by `viewser`, and is expected by
most ViEWS 3 tools, including `stepshift.views.StepshiftedModels` and
`views_partitioning.DataPartitioner`.

To create a mock dataset with this kind of indexing scheme, you can set a multiindex like so:

```
import pandas as pd
import numpy as np

data = pd.DataFrame(np.zeros((1024,1)), index = pd.MultiIndex.from_product((range(32), range(32))))
```
