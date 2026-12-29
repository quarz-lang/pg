# pg

A PostgreSQL client for [Quarz](https://quarz.dev), written in Quarz: it
speaks the server's wire protocol (version 3) over Quarz's sockets, so a
query suspends only the task that waits for it.

```toml
# Cog.toml of an application
[dependencies]
PG = { git = "https://github.com/quarz-lang/pg", tag = "v0.1.0" }
```

The API reference of the main branch is at <https://pg.api.quarz.dev>.

Work in progress. What exists:

- [PG::Wire]: big-endian integers and NUL-terminated strings, and
  [PG::MessageReader], which reads one backend message at a time.
- [PG::Frontend]: the messages a client sends (startup, password and
  SASL, simple and extended queries, sync, terminate).
- [PG::Backend]: the messages a server sends, decoded into an enum.

- `PG.connect(url)` / `PG.connect(host:, port:, user:, password:, ...)`:
  TCP or a unix socket (a `host` starting with `/`), authentication by
  SCRAM-SHA-256 and SCRAM-SHA-256-PLUS ([PG::Scram]), md5, cleartext (over a unix socket, or
  with `allow_cleartext: true`) or trust, `connect_timeout`. md5 and trust
  are accepted only from a server authenticated otherwise (a unix socket,
  or TLS verified against roots) unless `require_auth` (libpq's syntax:
  `?require_auth=md5`, `require_auth: "scram-sha-256"`) lists them: anyone
  answering as the server could otherwise ask for them. Server
  errors raise [PG::ServerError] (SQLSTATE `code`, `detail`, `hint`, ...).
  `options` (keyword or URL parameter, as libpq's) sends server
  settings for the session at startup:
  `?options=-c%20search_path%3Dapp` or `options: "-c statement_timeout=5s"`.
  `password:` also takes a `Bytes::Secret`, used with no `String` of it
  made (the cleartext and md5 messages, and md5's digest input, are
  still plain `Bytes`; SCRAM's salted password is a secret).
  The settings pg sends itself (`DateStyle`, `client_encoding`,
  `extra_float_digits`, `application_name`) keep pg's values: the server
  takes the startup message's own parameters over `options`.

- libpq's environment variables (pg#71): what the URL or the keywords
  do not give comes from the environment, as in libpq. The variables
  read are `PGHOST`, `PGPORT`, `PGUSER` (then `USER`), `PGPASSWORD`,
  `PGDATABASE`, `PGAPPNAME`, `PGCONNECT_TIMEOUT`, `PGSSLMODE`,
  `PGSSLROOTCERT`, `PGCHANNELBINDING` and `PGOPTIONS`. A value the URL or a keyword gives
  (an empty URL parameter included) is never replaced, and a variable
  set but empty counts as unset. A malformed variable is an
  `ArgumentError` naming it, never quoting its value; several hosts or
  ports (`a,b`) are refused. `PGPASSFILE` (`~/.pgpass`) and `PGSERVICE`
  are not read.

  So a program that inherits stray variables gets them for whatever
  its URL omits. Five of them matter for security:

  - `PGSSLMODE=disable` turns TLS off where the URL says nothing
    (the default is otherwise `prefer`, or `verify-full` with
    `sslrootcert=system`).
  - `PGCHANNELBINDING=disable` turns channel binding off where the URL
    says nothing (the default is otherwise `prefer`).
  - `PGOPTIONS` sets session settings.
  - `PGSSLROOTCERT` changes the roots the server is verified against.
  - `PGPASSWORD` is sent to whatever server asks for a password, as the
    password of whichever user connects.

  A URL that must not depend on the environment spells these out. To
  read no environment at all, pass `env: {}` to `PG.parse_url`,
  `PG.connect`, `PG::Pool.new` or `PG::Pool.open` (each defaults to
  the process's `ENV`); `PG::Pool.new(config)` reads nothing beyond
  its [PG::Config]. [PG::Testing]'s URLs spell `sslmode` and
  `channel_binding` (see there).

- TLS over TCP, through Quarz's [TLSSocket] (rustls), as `sslmode`
  (keyword or URL parameter) says; `conn.tls?` tells.

  | `sslmode` | |
  |---|---|
  | `disable` | plain |
  | `allow` | plain; when the server refuses the session (`hostssl` only), once more over TLS |
  | `prefer` (the default) | TLS when the server speaks it, else plain |
  | `require` | TLS, else [PG::ConnectionError] |
  | `verify-ca`, `verify-full` | TLS, the server's certificate and name verified |

  `sslrootcert` names the roots: a PEM file, or `system` for the
  system's store (then `sslmode` is `verify-full` unless given, and a
  weaker one than `verify-ca` is an [ArgumentError]). Without it,
  `~/.postgresql/root.crt` is read when it exists. With roots, `allow`,
  `prefer` and `require` verify the server as `verify-full` does (so a
  stale `root.crt` makes `require` fail); without them they encrypt
  without verifying, and `verify-ca` and `verify-full` fail. A unix
  socket never uses TLS, whatever `sslmode` says.

  ```crystal
  PG.connect("postgres://app@db.example/shop?sslmode=verify-full&sslrootcert=/etc/pg/ca.pem")
  ```

- Channel binding, as `channel_binding` (keyword or URL parameter) says:
  over TLS, SCRAM-SHA-256-PLUS ties the authentication to the server's
  certificate (`tls-server-end-point`), so that someone in the middle
  whose certificate the client accepts cannot pass it on.

  | `channel_binding` | |
  |---|---|
  | `disable` | never |
  | `prefer` (the default) | over TLS, when the server offers it |
  | `require` | always, else [PG::AuthenticationError] before a password or a proof is sent |

  `prefer` is no guarantee: a session in plain, a server that asks for
  another method, or someone in the middle who reaches the server without
  TLS goes unnoticed. Only `require` rules these out.

  **A certificate signed with Ed25519, Ed448 or SHA-3 gives no binding**:
  when its server offers SCRAM-SHA-256-PLUS (PostgreSQL does, over TLS),
  `prefer`, the default, fails as `require` does. Connect to such a server
  with `channel_binding=disable`, and verify its certificate
  (`sslmode=verify-full`).

- `conn.exec(sql)` (simple protocol; several statements: the last
  statement's result; `exec_all` returns all of them) and `conn.query(sql, params)`
  (extended protocol, `$1`... sent apart from the SQL: nil, Int, Float,
  String, Bool, Bytes, Time, Date, Decimal, Symbol or an [Array] of one
  of them; or a [JSON::Value]),
  returning a [PG::Result]: columns, [PG::Row]s with the server's text
  (`row["name"]`) and typed readers (`int`, `float`, `string`, `bool`,
  `bytes`, `time`, `date`, `decimal`, `json`, each with a `?` form for
  NULL; for arrays `ints`, `floats`, `strings`, `bools`, `times`,
  `dates`, `decimals`),
  `command_tag`, `affected`. A result is held in memory whole: the call
  returns once the server has sent every row (a single message past
  1 GB is refused). For a result that may be large, ask for fewer rows
  (`LIMIT`, with a key to go on from), or read it in pieces through a
  SQL cursor inside a transaction:

  ```crystal
  conn.transaction do |c|
    c.exec("DECLARE big CURSOR FOR SELECT id, body FROM events")
    loop do
      rows = c.exec("FETCH 1000 FROM big").rows
      break if rows.empty?
      rows.each { |r| puts r.string("body") }
    end
  end
  ```

- Decimals (#40). `row.decimal(i)` reads a `numeric` column as a
  [Decimal], exactly and with its scale (`19.990` reads with scale 3;
  `row.float` still reads it as a [Float]), `decimals` a `numeric[]`; a
  [Decimal] parameter is sent as its text, which a `numeric` column or
  `$1::numeric` takes exactly, and an [Array] of them as a `numeric[]`.
  What a [Decimal] cannot hold raises [ArgumentError] naming the value
  (cut to 40 characters): `NaN`, `Infinity` and `-Infinity`, and a
  value beyond its limits (1,000 fraction digits, 10,000 digits); read
  such a column with `string`.
- Dates (#38). `row.date(i)` reads a `date` column as a [Date]
  (`row.time` still reads it as a [Time] at midnight UTC), `dates` a
  `date[]`; a [Date] parameter is sent as its ISO text (`2026-11-20`),
  which a `date` column or `$1::date` takes, and an [Array] of them as
  a `date[]`. What a [Date] cannot hold raises [ArgumentError] naming
  the value: `infinity` and `-infinity`, a year beyond 9999, a BC date
  (`0044-03-15 BC`); read such a column with `string`.
- JSON (#36). `row.json(i)` reads a `json` or `jsonb` column (or any
  column holding JSON text) as a [JSON::Value] ([JSON.parse] of the text
  the server sends; text that is not JSON raises [ArgumentError], as the
  other readers do for a value they cannot decode): SQL's NULL
  is nil for `json?` (a [PG::NullError] for `json`), the document
  `null` is [JSON::Value::Null]. A [JSON::Value] parameter is sent as
  its compact text ([JSON.generate]), which a `jsonb` column, or
  `$1::jsonb`, takes; an [Array] of them is refused ([ArgumentError]),
  not sent as a `jsonb[]`. Numbers: a [JSON::Value] number is an [Int], an
  exact [Integer] beyond an [Int], or a [Float] for a fraction or an
  exponent, while `jsonb` keeps any decimal exactly; so a fraction read
  and written back may change (a [Float] keeps about 17 digits), and an
  integer of any size is kept.
  After an error the connection stays usable.
- Arrays. An [Array] parameter is one parameter, a one-dimensional
  PostgreSQL array in text format (`{1,2,3}`, `{"b,c",NULL}`), however
  long: `WHERE id = ANY($1)` with 70,000 ids is one parameter and one
  prepared statement, not 70,000 (the protocol's limit is 65535
  parameters). Its elements are of one class ([ArgumentError] for mixed
  classes or a nested array) and nil is NULL. Its type:

  | Elements | Sent as | A bare `unnest($1)`, `SELECT $1` |
  |---|---|---|
  | Int | `int8[]` | needs no cast |
  | Bool | `bool[]` | needs no cast |
  | Bytes | `bytea[]` | needs no cast |
  | Float, String, Symbol, Time | untyped, as their scalars | needs one: `$1::text[]` |
  | none (empty, or nils only) | untyped | needs one: `$1::bigint[]` |

  Untyped, the server infers the type from the context, so that the
  column decides, as for a scalar: `= ANY($1)` beside a `uuid`, `date`,
  enum, `citext`, `numeric`, `real` or `timestamp` column compares as
  that column does (typed, a `text[]` would not meet a `uuid` column and
  a `timestamptz[]` would shift a `timestamp` column's values by the
  session's time zone). Scalar parameters are untyped, as before. The
  array readers return
  `Array[T?]` (NULL elements as nil), with a `?` form for a NULL array;
  an array of more than one dimension raises [ArgumentError] (`row[...]`
  gives its text).
- `conn.transaction { |c| ... }`: BEGIN, then COMMIT, or ROLLBACK when
  the block raises; `on_notice { |fields| ... }`.

```crystal
conn = PG.connect("postgres://ann:secret@localhost/shop")
conn.query("SELECT id, name FROM users WHERE id = $1", [42]).each do |row|
  puts "#{row.int("id")} #{row.string("name")}"
end
conn.close
```

Errors: [PG::Error] is the root of every error the cog raises.
[PG::ServerError] is what the server reported (SQLSTATE `code`,
`detail`, `hint`, `position`; a refused login included, 28P01 for a wrong
password); [PG::ConnectionError] (with [PG::AuthenticationError] and
[PG::ProtocolError] under it) means the connection failed or cannot be
used any further; [PG::TransactionError] and [PG::NullError] are misuses.


- `query` prepares each SQL text once per element types of its array
  parameters (Parse fixes the parameters' types; their lengths do not
  matter, so one statement serves every length; an `= ANY($1)` used
  with both empty and non-empty arrays holds two) and keeps the
  `statement_cache_size` (default 100; 0 for a pooler in transaction
  mode) most recently used statements; one the server no longer has
  (26000) or says changed under it (0A000, outside a transaction) is
  prepared again and the call retried once.

- `PG::Pool.open(url, size:, checkout_timeout:, idle_timeout:) { |pool| ... }` (or
  [PG::Pool.new] and `#close`): connections shared by tasks on any
  worker. An idle connection is kept as a Shareable [PG::Lease] (its
  socket and session state); `pool.with { |c| ... }` makes a
  [PG::Connection] of one in the calling task, runs an ordinary block,
  and gives it back (rolled back first if the block left a transaction
  open; closed instead if it broke or a call was cut short, and replaced
  when needed; a statement cut short by a cancellation or a timeout is
  cancelled on the server first, see below). `pool.exec`, `pool.query`, `pool.transaction` are
  shortcuts. `checkout_timeout` bounds the wait for a free connection
  ([PG::PoolTimeout]). A connection idle for longer than `idle_timeout`
  (5 minutes; nil keeps them) is closed when the pool is next used, the
  most recently given back being taken first, so the pool shrinks after
  a burst. Prepared statements stay with their connection.
  [PG::Connection#release] and `.adopt` move a single connection between
  tasks the same way.

  A connection given back is only rolled back and stops listening
  (below): what the work set in its session carries over to the next
  user of the connection, namely settings (`SET`,
  `set_config(..., false)`), `SET ROLE` and `SET SESSION AUTHORIZATION`,
  temporary tables, session advisory locks, and statements prepared with
  `PREPARE`. Set what belongs to one request (a tenant, a role for
  row-level security) with `SET LOCAL`, or `set_config(..., true)`,
  inside a transaction, which ends it at commit or rollback:

```crystal
pool.transaction do |c|
  c.query("SELECT set_config('app.tenant', $1, true)", [tenant])
  c.query("SELECT * FROM orders")
end
```

  Work that wants a clean session may run `DISCARD ALL` itself in
  `pool.with`, outside a transaction: the connection forgets its cached
  statements when it sees that command's tag, so the next `query`
  prepares them again. The pool does not do it at every checkin, which
  would cost a round trip and empty the statement cache each time.

```crystal
PG::Pool.open("postgres://app@localhost/shop", size: 8) do |pool|
  Task.scope do |s|
    100.times { |i| s.spawn { pool.query("INSERT INTO hits VALUES ($1)", [i]) } }
  end
end
```

- LISTEN/NOTIFY: `conn.listen(channel)` (the name quoted as an
  identifier), `unlisten(channel)`, `unlisten_all`, `listening?`, and
  `notify(channel, payload = "")` (`pg_notify`; delivered at commit
  inside a transaction; a payload under 8000 bytes). A channel name has
  1 to 63 bytes ([ArgumentError] otherwise).
  `conn.wait_for_notify(timeout: 5.seconds)` gives the next
  [PG::Notification] (`channel`, `payload`, the notifier's
  `process_id`), or nil at the timeout (`nil` waits without limit).
  Notifications that arrive while the connection runs queries are
  queued, in order: `wait_for_notify` takes those first, and
  `conn.notifications` takes them all without reading the socket. The
  queue and the channels go with a [PG::Lease]. The queue has no bound:
  a connection that listens must take its notifications, or they pile
  up in memory for as long as it lives.

  The wait suspends only its task, and [Task.timeout] and `cancel`
  interrupt it. It waits for the socket to be readable before reading a
  message, so an interruption between messages (nearly always) leaves
  the connection usable; one in the middle of a message closes it, as
  for a query cut short. A connection is one task's, so to hand
  notifications to other tasks, listen on a connection of its own in a
  task of its own and send them on a [Channel] (this runs until
  cancelled):

```crystal
notes = Channel[PG::Notification].new(100)
Task.scope do |s|
  s.spawn do
    conn = PG.connect(url)
    begin
      conn.listen("jobs")
      loop do
        if (n = conn.wait_for_notify)
          notes.send(n)
        end
      end
    ensure
      conn.close
    end
  end
  s.spawn do
    while (n = notes.receive?)
      puts n.payload
    end
  end
end
```

  Listen with `listen`, not `exec("LISTEN ...")`, which is not tracked.
  [PG::Pool] sends `UNLISTEN *` on a connection given back that
  `listening?`, and drops what it received: use a dedicated
  [PG.connect] for a listener.

- [PG::Testing], for the tests of a program or cog that uses pg:
  `PG::Testing.with_cluster { |url| ... }` runs the block against
  `PG_TEST_URL`'s server when that is set, or else a throwaway cluster
  made with PostgreSQL's own programs (`initdb`, `pg_ctl`) in a
  temporary directory, removed afterwards; [PG::Testing::Unavailable]
  when there is neither. [PG::Testing.start] and `start_or_reason`
  keep one server for a test class (`startup`/`shutdown`, omitting the
  tests when there is none). Given `certificate:` and `private_key:`
  (PEM), the cluster is always a throwaway one, with TLS on.

- A query cut short by a task's cancellation or a [Task.timeout] sends a
  CancelRequest so the server stops the statement, then closes the
  connection (pg#14). The cancel goes on a connection of its own to the
  same server (the address the session reached, or its UNIX socket),
  over TLS with the session's own TLS configuration when the session
  went over TLS (never in clear then; PostgreSQL 17's libpq does the
  same), within 5 seconds, which add to the interrupted call only when
  the server does not answer. A cancel that cannot be sent is dropped:
  the call raises its own Cancelled or Timeout. No cancel is sent while
  waiting for a notification, or for a statement that has finished.

- Tracing through the standard `Trace` module (`require "trace"`):
  `pg.query` for each [PG::Connection#query], [PG::Connection#exec] and
  `exec_all` (one for all of a call's statements), `pg.connect`,
  `pg.transaction` (its BEGIN, COMMIT and ROLLBACK inside it), and the
  events `pg.pool.wait` (a call that waited for a connection),
  `pg.cancel` and `pg.query.reprepared`. Their payloads give the SQL
  text as written, the protocol, the number of parameters, the row count,
  the command, a failure's SQLSTATE, the host, the port and the database
  the URL names; never the user, the password, a parameter's value or an
  error's message (`src/trace.qz` lists them). With nothing subscribed
  each costs one `Trace.on?` check.

Not yet: COPY, client certificates.

## Differences from libpq

For now, to be revisited:

- A URL without a host connects to localhost over TCP (libpq: the
  default unix socket).
- One host per URL (libpq takes a comma-separated list).
- The default user is `$PGUSER`, then `$USER` (libpq: the operating
  system's user name).
- `verify-ca` verifies the server's name too, as `verify-full` does
  (stricter than libpq: rustls has no chain-only verification), and so
  do `allow`, `prefer` and `require` when there are roots (libpq
  verifies them as `verify-ca`): a server reached by a name or address
  its certificate does not list is refused. For the same reason
  `sslrootcert=system` accepts `verify-ca` (libpq: `verify-full` only).
- No client certificates (`sslcert`, `sslkey`, `sslpassword`), no
  revocation lists (`sslcrl`), no direct TLS negotiation
  (`sslnegotiation=postgres` only): the others raise [ArgumentError].
- A certificate signed with SHA-3 gives no channel binding (libpq
  binds to it).
- `sslmode=allow` with `channel_binding=require` always fails: the first
  attempt is in plain, and is not made again over TLS (libpq does, when
  the server refuses the plain one). Use `sslmode=require`.
- With `sslmode=prefer`, a server that agrees to TLS and then fails the
  handshake (a stale `root.crt` included) is an error (libpq tries
  again in plain).
- A SCRAM iteration count above 1,000,000 is refused unless the
  connection raises `max_scram_iterations`, and one below 4096 (the
  minimum RFC 7677 recommends, PostgreSQL's default) unless it lowers
  `min_scram_iterations` (keywords or URL parameters), for a server
  whose administrator set `scram_iterations` lower.

## Development

`quarz test` runs the tests, `quarz test --doc` the documentation's
examples. The integration tests use [PG::Testing]: `PG_TEST_URL` when it
is set; otherwise, where PostgreSQL's server programs are installed
(`/usr/lib/postgresql/*/bin`), a throwaway cluster in a temporary
directory (SCRAM-SHA-256, a random port on 127.0.0.1), removed
afterwards; with neither, they are omitted. The TLS tests
(`test/tls_test.qz`) always make clusters of their own, with the
certificates of `test/fixtures/tls/`, and are omitted without `initdb`. Licensed under MIT No Attribution (LICENSE).

To develop another cog against a local checkout of pg, write
`Cog.local.toml` beside that cog's `Cog.toml` (git should ignore it;
`quarz cog init` lists it in `.gitignore`):

```toml
[patch]
PG = { path = "../quarz-pg" }
```

That cog's lock ignores the file: it keeps pg's git source.
