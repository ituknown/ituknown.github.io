# INSERT SELECT 语法 (/docs/database/basics/INSERT%20SELECT%20%E8%AF%AD%E6%B3%95)

```sql
INSERT INTO dest_table (column1, column2, column3)
SELECT column1, column2, column3
FROM source_table
WHERE some_condition;
```