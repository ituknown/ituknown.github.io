# UPDATE SELECT 语法 (/docs/database/basics/UPDATE%20SELECT%20%E8%AF%AD%E6%B3%95)

**单表：使用子查询**

```sql
UPDATE table t1
[LEFT/RIGHT] JOIN (
  SELECT column...
  FROM table
  WHERE some_condition
) AS t2 ON t1.column = t2.column
SET t1.column = t2.column...
[WHERE some_condition]
```

**多表：使用 JOIN 查询**

```sql
UPDATE table1 t1
[LEFT/RIGHT] JOIN table2 t2 ON t1.column = t2.column
SET t1.column = t2.column...
[WHERE some_condition]
```