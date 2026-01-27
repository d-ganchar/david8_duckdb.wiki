Query example:

```python
from david8.predicates import ne, ne_c
from david8.expressions import col
from david8.joins import left
from david8.functions import count
from david8_duckdb import get_qb

qb = get_qb()
query = (
    qb.with_(
        (
            'events',
            qb.select('system_name', 'day').from_parquet('new_version.parquet')
            .where(ne('version', 'v1'))
            .union(
                qb
                .select('name', 'day')
                .from_json('new_version.json')
                .where(ne_c('name', 'full_name'))
            )
        )
    )
    .select(
        col('n.real_name').as_('name'),
        col('e.day').as_('day'),
        count('*').as_('events_count')
    )
    .from_table('events', 'e')
    .join(
        left().table('event_names').as_('n').using('system_name')
    )
    .group_by('n.real_name', 'e.day')
    .order_by_desc('e.day')
)

print(query.get_sql())
# WITH events AS (
#     SELECT system_name, day
#       FROM read_parquet('new_version.parquet')
#      WHERE version != ?
#      UNION ALL
#     SELECT name, day
#       FROM read_json('new_version.json')
#      WHERE name != full_name
# )
# SELECT n.real_name AS name,
#        e.day AS day,
#        count(*) AS events_count
#   FROM events AS e
#   LEFT JOIN event_names AS n USING (system_name)
#  GROUP BY n.real_name, e.day
#  ORDER BY e.day DESC

print(query.get_tuple_parameters())  # ('v1',)
```

To install:

```bash
$ pip install david8-duckdb
```

To init DuckDB query builder:

```python
from david8_duckdb import get_qb

qb = get_qb()
```

### Implementations

| Description   |      Examples / Tests      |
|----------|:--------:|
| `SELECT` from files: `csv`, `json`, `json_objects`, `ndjson_objects`, `json_objects_auto`, `parquet`, `xlsx`, see [File loading](https://duckdb.org/docs/stable/data/overview) | [test_select.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_select.py) |
| [COPY TO](https://duckdb.org/docs/stable/sql/statements/copy#copy--to) | [test_copy_to.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_copy_to.py)

### etc

- [Issues](https://github.com/d-ganchar/david8_duckdb/issues) / [Milestones](https://github.com/d-ganchar/david8_duckdb/milestones) / [releases](https://github.com/d-ganchar/david8_duckdb/Releases)