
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
