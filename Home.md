### Install and Initialization

```bash
$ pip install david8-duckdb
```

```python
from david8_duckdb import get_qb

qb = get_qb()
```

:bulb: [See](https://github.com/d-ganchar/david8/wiki/Quick-Start) **core API** and how to enable logging and format SQL

:bulb: Use the [breaking change](https://github.com/d-ganchar/david8_duckdb/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22breaking%20change%22) label to track backward-incompatible changes across future [releases](https://github.com/d-ganchar/david8_duckdb/releases)

### Query example

```python
from david8.predicates import ne, ne_c
from david8.expressions import col, desc as d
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
    .order_by(d('e.day'))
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

### Links

- [DML](https://github.com/d-ganchar/david8_duckdb/wiki/DML)
- [DQL](https://github.com/d-ganchar/david8_duckdb/wiki/DQL)
- [SQL Statements](https://github.com/d-ganchar/david8_duckdb/wiki/SQL-Statements)
- [Tests](https://github.com/d-ganchar/david8_duckdb/tree/main/tests)
- [Issues](https://github.com/d-ganchar/david8_duckdb/issues) / [Milestones](https://github.com/d-ganchar/david8_duckdb/milestones)
- [david8](https://github.com/d-ganchar/david8/wiki) Wiki

### Package Structure
```bash
├── core                     # core extension
├── functions_json.py        # Deprecated since 0.5.0b1, will be removed in 0.1.0. Use functions.py
├── functions_reg_ex.py      # Deprecated since 0.5.0b1, will be removed in 0.1.0. Use functions.py
├── functions_ts.py          # Deprecated since 0.5.0b1, will be removed in 0.1.0. Use functions.py
# public API
├── functions.py             # duckdb functions: age(), json_extract()...
├── joins.py                 # duckdb joins: positional()...
├── expressions.py           # duckdb sql expressions: exclude(), replace(), columns()...
└── protocols
```