This is where all internal assumptions and quirks regarding the implementation of the SQL:2003 standard in OpenMemDB will be recorded.

### DataTypes
#### Exact numeric types
Comparison operations:

1. Comparing either two NULL exact numeric types or one non-NULL exact numeric with a NULL exact numeric will return SQL_UNKNOWN as its truth value. This applies to all comparison operations.

#### Statement parsing
* Dates must comply to the ISO 8601 format (YYYY-MM-DD)
* Times must comply to the ISO 8601 format that uses colons as separators
 * Supported formats are HH, HH:MM, HH:MM:SS
* Floats must not end with a period (e.g. 2. instead of 2.0)
* Boolean values must be written as TRUE or FALSE

### SQL Statement Syntax
#### SELECT
* All columns must be prefixed with their respective table (e.g. `SELECT A.x, A.y FROM A;`)
* One table per query (This is due to technical challenges and time constraints)
* Separate operators and terms in boolean expressions by a space (e.g. `SELECT A.x FROM A WHERE A.y = 1 AND A.z = 2;`)