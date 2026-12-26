# sqlite

SQLite for [Nili](https://www.nili-lang.org).

```
nili add sqlite
```

It uses the SQLite of your system, so say that in your `nili.toml`, above `[packages]`:

```toml
link = ["-lsqlite3"]
```

On Debian and Ubuntu that is the package `libsqlite3-dev`, on Fedora `sqlite-devel`, on Arch `sqlite`. macOS comes with it.

```nili
import sqlite;

func notes() -> Result[int, String] {
    db = sqlite.open("notes.db")?;
    db.script("create table if not exists notes (id integer primary key, body text not null, stars int)")?;

    db.run("insert into notes (body, stars) values (?, ?)", &Vec.from([sqlite.text_of("buy fish"), sqlite.int_of(3)]))?;

    for row in db.query("select id, body from notes where stars > ?", &Vec.from([sqlite.int_of(2)]))? {
        print(row.int_at("id").unwrap(), row.text_at("body").unwrap());
    }
    return Ok(db.last_id());
}

func main() {
    if let Err(e) = notes() {
        print("error:", e);
    }
}
```

## What there is

- `open(path) -> Result[Db, String]`, `":memory:"` for one that is gone at the end. It closes when the value goes away
- `db.script(sql)`: any number of statements without values, also `begin` and `commit`
- `db.run(sql, &values)`: one statement, gives how many rows it changed. `db.last_id()` is the id of the last insert
- `db.query(sql, &values)`: the rows as a `Vec[Row]`
- `db.prepare(sql)`: a statement to use many times, with `run` and `query`. For more rows than fit in memory
  `s.start(&values)?` and then `s.next()?`, which gives an `Option[Row]`
- Values go in for each `?`: `int_of`, `real_of`, `text_of`, `blob_of` and `Value.Null`. Never put them into the sql text
- `row.int_at("id")`, `real_at`, `text_at`, `blob_at`: `None` for a NULL, another type or a name that is not there

`nili test` runs the tests. Tried on Linux.
