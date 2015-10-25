This is where all internal assumptions and quirks regarding the implementation of the SQL:2003 standard in OpenMemDB will be recorded.

### DataTypes
#### Exact numeric types
Comparison operations:

1. Comparing either two NULL exact numeric types or one non-NULL exact numeric with a NULL exact numeric will return SQL_UNKNOWN as its truth value. This applies to all comparison operations.