## Tips
### sqlxでバルクインサート
[QueryBuilder](https://docs.rs/sqlx-core/latest/sqlx_core/query_builder/struct.QueryBuilder.html#example-mysql) を使う

https://github.com/launchbadge/sqlx/issues/294#issuecomment-1678016821

### `Some` なら更新する、 `None` ならしない
`IFNULL` を使う。

`UPDATE items SET title = IFNULL(?, title) WHERE id = ?;`

### `Some` なら検索対象にする、 `None` ならしない
`IFNULL` を使う。`COALESCE` でも可。

`SELECT items WHERE id = IFNULL(?, id);`

ただし、インデックスが効かないっぽい。