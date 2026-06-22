### Install

```bash
$ pip install david8-duckdb
```

:bulb: [See](https://github.com/d-ganchar/david8/wiki/Quick-Start) how to enable logging and format SQL

### Query example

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

### Implementations

| Description   |      Examples / Tests      |
|----------|:--------:|
| [COPY TO](https://duckdb.org/docs/stable/sql/statements/copy#copy--to) | [test_copy_to.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_copy_to.py) |
| [EXPORT / IMPORT DB](https://duckdb.org/docs/stable/sql/statements/export) | [test_export_db.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_export_db.py)

### Functions

| Description   |      Examples / Tests      |  module |
|----------|:-------------:|------:|
| [json](https://duckdb.org/docs/stable/data/json/json_functions) | [test_functions_json.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_functions_json.py) | [functions_json.py](https://github.com/d-ganchar/david8_duckdb/blob/main/david8_duckdb/functions_json.py) |
| [timestamp](https://duckdb.org/docs/stable/sql/functions/timestamp) | [test_functions_ts.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_functions_ts.py) | [functions_ts.py](https://github.com/d-ganchar/david8_duckdb/blob/main/david8_duckdb/functions_ts.py) |
| [Regular Expressions](https://duckdb.org/docs/stable/sql/functions/regular_expressions) | [test_functions_reg_ex.py](https://github.com/d-ganchar/david8_duckdb/blob/main/tests/test_functions_reg_ex.py) | [functions_reg_ex.py](https://github.com/d-ganchar/david8_duckdb/blob/main/david8_duckdb/functions_reg_ex.py) |

### Links

- [DML](https://github.com/d-ganchar/david8_duckdb/wiki/DML)
- [DQL](https://github.com/d-ganchar/david8_duckdb/wiki/DQL)
- [Tests](https://github.com/d-ganchar/david8_duckdb/tree/main/tests)
- [Issues](https://github.com/d-ganchar/david8_duckdb/issues) / [Milestones](https://github.com/d-ganchar/david8_duckdb/milestones) / [Releases](https://github.com/d-ganchar/david8_duckdb/Releases)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki