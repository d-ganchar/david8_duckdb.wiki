### [File loading](https://duckdb.org/docs/stable/data/overview)

The query builder implements an interface for generation queries over file-based data sources, examples:

```python
qb.select('*').from_csv('flights1.csv', 'flights2.csv')
qb.select('*').from_json('todos1.json', 'todos2.json')
qb.select('*').from_json('todos1.json', 'todos2.json')
qb.select('*').from_json_objects('todos1.json', 'todos2.json')
qb.select('*').from_ndjson_objects('todos1.json', 'todos2.json')
qb.select('*').from_json_objects_auto('todos1.json', 'todos2.json')
qb.select('*').from_parquet('file1.parquet', 'file2.parquet')
qb.select('*').from_xlsx('test.xlsx')
```

See [test_select.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_select.py)

### [Pivot](https://duckdb.org/docs/stable/sql/statements/pivot) / [Unpivot](https://duckdb.org/docs/stable/sql/statements/unpivot)

```python
from david8.functions import sum_

query = (
    qb
    .pivot('cities')
    .on('country', 'name')
    .using(
        sum_('population').as_('total'),
        sum_('population').as_('max'),
    )
    .group_by('country')
    .order_by('total')
    .order_by('country', desc=False)
    .limit(10)
).get_sql()

# PIVOT cities
# ON country, name
# USING sum(population) AS total, sum(population) AS max
# GROUP BY country
# ORDER BY total DESC, country
# LIMIT 10

(
    qb
    .unpivot('monthly_sales')
    .on('jan', 'feb', 'mar', 'apr', 'may', 'jun')
    .into('month', 'sales')
    .order_by('sales')
    .order_by('month', desc=False)
    .limit(10)
).get_sql()

#  UNPIVOT monthly_sales
#  ON jan, feb, mar, apr, may, jun
#  INTO NAME month
#  VALUE sales
#  ORDER BY sales DESC, month
#  LIMIT 10
```

See [test_dql.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_dql.py)

### JOINS

[positional](https://duckdb.org/docs/stable/sql/query_syntax/from#positional-joins)

```python
from david8_duckdb.joins import positional

qb.select('*').from_table('table1').join(positional('pos_table')).get_sql()
# SELECT * FROM table1 POSITIONAL JOIN pos_table
```

### Links

- [Common PostgreSQL / DuckDB functions](https://github.com/d-ganchar/david8/wiki/DQL#common-postgresql--duckdb-functions)