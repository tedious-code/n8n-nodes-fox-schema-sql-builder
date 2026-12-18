# Fox Schema SQL Builder (n8n community node)

Multi-dialect **SQL Builder** for [n8n](https://n8n.io), powered by the published [`foxschema`](https://www.npmjs.com/package/foxschema) package (catalog + SQL tooling from FoxSchema).

Supported dialects: **PostgreSQL**, **CockroachDB**, **YugabyteDB**, **Amazon Redshift**, **MySQL**, **MariaDB**, **TiDB**, **SQL Server**, **Azure SQL**, **Oracle**, **SQLite**, **DuckDB**, **ClickHouse**.

**Db2 is not supported.** Native `ibm_db` cannot install through n8n’s community-node installer. For Db2, use [`n8n-nodes-db2-sql-builder`](https://github.com/tedious-code/n8n-nodes-db2-sql-builder) with a custom Docker image.

---

## Demo & Screenshots

- **Sample workflow:** [examples/sample-workflow-sql-builder.json](examples/sample-workflow-sql-builder.json)

### Canvas Execution (Visual Row Query)
Queries `orders` in PostgreSQL (`demo_a` schema) with visual column selection, `ORDER BY total DESC`, and `LIMIT 10` — no raw SQL required.

![Canvas Execution](https://raw.githubusercontent.com/tedious-code/n8n-nodes-fox-schema-sql-builder/main/screenshots/canvas-executed.png)

### Node Configuration, Input & Output
![Node Input and Output](https://raw.githubusercontent.com/tedious-code/n8n-nodes-fox-schema-sql-builder/main/screenshots/node-input-output.png)

### Example Configuration & Output (`Row → Get`)

Configuration:
- **Credential:** `Fox Schema DB Postgres (demo_a)`
- **Resource / Operation:** `Row` → `Get`
- **Table / View:** `orders` (loaded via FoxSchema catalog introspection)
- **Select:** `id`, `customer_id`, `total`, `status`, `notes`
- **Order By:** `total DESC` · **Limit:** `10`

Output (4 items):
```json
[
  { "id": 101, "customer_id": 1, "total": "698.00", "status": "delivered", "notes": "Annual enterprise renewal" },
  { "id": 103, "customer_id": 2, "total": "248.00", "status": "pending", "notes": "Awaiting wire confirmation" },
  { "id": 102, "customer_id": 1, "total": "199.00", "status": "confirmed", "notes": "Additional seat" },
  { "id": 104, "customer_id": 3, "total": "49.00", "status": "shipped", "notes": "Starter pack" }
]
```

---

## Install (community node)

1. In n8n: **Settings → Community nodes → Install**
2. Package name: `n8n-nodes-fox-schema-sql-builder`
3. Restart n8n if required

This package **does not** ship database drivers. Install succeeds on normal n8n hosts (including environments that cannot compile native addons).

### Runtime drivers (install on the n8n host)

Install only the driver(s) you need on the n8n host (or bake them into your image):

| Dialect | npm package |
|---|---|
| PostgreSQL / CockroachDB / YugabyteDB / Redshift | `pg` |
| MySQL / MariaDB / TiDB | `mysql2` |
| SQL Server / Azure SQL | `mssql` |
| Oracle | `oracledb` (+ Oracle Instant Client on the host) |
| SQLite | `better-sqlite3` |
| DuckDB | `@duckdb/node-api` |
| ClickHouse | `@clickhouse/client` |

Example (self-hosted):

```bash
cd ~/.n8n
npm install pg mysql2 mssql
# Optional: oracledb better-sqlite3 @duckdb/node-api @clickhouse/client
```

---

## Features

### Schema browser (FoxSchema)

- Lists **tables**, **views**, **procedures**, and **functions**
- Tables / views → selectable **columns**
- Procedures / functions → **IN / OUT / INOUT** parameters

### Row operations

- Get / Create / Update / Delete with visual SELECT, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT

### Routine operations

- **Call Procedure** / **Call Function** (one routine per node)
- Parameter modes: **Form** (catalog IN/INOUT list), **From Item** (map incoming JSON by name + optional overrides), **JSON** object
- OUT parameters are not captured yet (bound as null). Fan-out multiple calls with separate nodes or Split in Batches.

### Execute Query

- Multi-statement workflows with bindings, preview/dry-run, optional transactions

---

## Credentials

Create a **Fox Schema Database** credential:

- Dialect (postgres, cockroachdb, yugabytedb, redshift, mysql, mariadb, tidb, sqlserver, azuresql, oracle, sqlite, duckdb, clickhouse)
- Host, port, database/service, username, password (hidden for SQLite / DuckDB — those use a file path)
- Schema (optional; defaults: `public`, `dbo`, database name, Oracle username, or DuckDB `main`)
- SSL options (Azure SQL always encrypts)

---

## Security note

Restrict n8n database credentials to the least privilege needed. Keep **Allow Unsafe SQL** off unless every workflow editor is trusted.

---

## Development

```bash
pnpm install
pnpm build
pnpm test
pnpm validate:n8n
pnpm scan:n8n
```

`pnpm build` vendors a CJS copy of the FoxSchema db/sql runtime into `nodes/vendor/foxschema-core.cjs` (copied to `dist/`). Drivers stay external and must be installed on the n8n host. The package has **no runtime `dependencies`** (required for n8n verified community nodes); the vendor bundle is built from the sibling `foxSchema` monorepo (or `@foxschema/*`).

### E2E against foxSchema seeds

Reuse the sibling [foxSchema](https://github.com/tedious-code/foxschema) Docker demo (`demo_a`):

```bash
# Start + seed Postgres (and MySQL by default)
pnpm seed:foxschema

# Or a single dialect / everything
pnpm seed:foxschema postgres
pnpm seed:foxschema all

# Run live catalog + query checks (skips dialects that are down)
pnpm test:e2e

# Fail instead of skip when a dialect is unreachable
FOX_E2E=1 pnpm test:e2e
```

Seed credentials match foxSchema compose defaults (`foxuser` / `foxpass`, schema `demo_a`). Override with `FOX_E2E_PG_*`, `FOX_E2E_MYSQL_*`, etc. if needed.

### Test inside the n8n Db2 image

Uses `5nickels/n8n-nodes-db2-sql-builder:latest` (linux/amd64) and mounts this package under `N8N_CUSTOM_EXTENSIONS`:

```bash
pnpm test:n8n
# → http://127.0.0.1:5678
# Fox Schema SQL Builder + baked-in Db2 SQL Builder both available
```

The compose file joins the external `foxschema_default` network so credentials can use container DNS:

| Dialect | Host | Port | Database | User / Pass | Schema |
|---|---|---|---|---|---|
| PostgreSQL | `foxschema-postgres` | 5432 | `foxdb` | `foxuser` / `foxpass` | `demo_a` |
| MySQL | `foxschema-mysql` | 3306 | `demo_a` | `foxuser` / `foxpass` | `demo_a` |

Do **not** put your n8n login (`email@…`) into the Fox Schema Database credential — that credential is for the SQL database only.

After editing the credential, click **Test** then reopen the Table/View list. Catalog errors now surface in the UI instead of a silent “No results”.

Stop with `docker compose down`.
