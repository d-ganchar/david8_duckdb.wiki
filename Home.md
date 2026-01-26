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