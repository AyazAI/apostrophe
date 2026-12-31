---
"@apostrophecms/db-connect": patch
---

Range queries (`$gt`, `$gte`, `$lt`, `$lte`) compare numbers only with numbers and strings only with strings, as MongoDB does. Previously, on PostgreSQL, a range query for a number failed with "invalid input syntax for type numeric" if any document had text in that field, and so did creating an index with `type: 'number'`. On SQLite, such a query also returned documents with text, dates, arrays or objects in the field.
