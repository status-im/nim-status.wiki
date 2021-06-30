## Mismatched objects and columns
If you see an error in the log that looks like
```
error="'intVal' is not accessible using discriminant 'kind' of type 'DbValue'"
```
It is likely that there was a query executed for an object that has a mismatch between the columns that exist in the database and the fields on the type.