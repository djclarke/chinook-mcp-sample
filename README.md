# chinook-mcp-sample

A [Persidom MCP](https://github.com/djclarke/Persidom-MCP) server definition for a support desk over stock
[Chinook](https://github.com/lerocha/chinook-database) in PostgreSQL, generated into its own repository one step at a
time. It is the worked example of a **definition repository**
([server-definition 3.6](https://github.com/djclarke/Persidom-MCP/blob/main/design/server-definition.md#36-generating-into-a-git-repository)):
the definition lives in `mcp/support-desk/`, and the git history is the design record.

Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or EclipseLink project,
so commands and formats can still change.

## Read the history

Each commit is one step the user accepted, and its message records what the skill asked, what the user answered,
what was applied and what was checked
([decision R](https://github.com/djclarke/Persidom-MCP/blob/main/design/decisions.md#r-decisions-are-recorded-in-the-commits)).
Trailers carry the step, the runtime and the definition's fingerprint, the same value the server writes into every
audit record:

```sh
git log --reverse --format='%h %s%n%b' -- mcp/support-desk
git log --format='%h %(trailers:key=Skill-Step,valueonly,separator=) %(trailers:key=Definition-Fingerprint,valueonly)'
```

| Step | What was decided |
|---|---|
| `init` | A support desk: start from `invoice_line` and follow foreign keys three steps out; playlists left out |
| `edit` | Invoice lines are `lines`; add a support agent's customers and a manager's team; drop fax numbers and birth dates; describe what names don't say |
| `kinds` | Genres and media types are reference data; everything else is external. One store, so no tenancy |
| `queries` | A customer's purchases with tracks and albums |
| `reports` | Sales by genre and by country for a period |
| `writes` | Support may correct a customer's email, phone or company, locked on the changed attributes; no change history |
| `build` | Host it: clients reach it over HTTP and sign in with OAuth, tried in Docker from this repository |
| `tests` | Four definition tests: the two reports, a customer's purchases, a customer lookup, and the contact write with its `CONFLICT` |

Everything about an entity is in its own files in `mcp/support-desk/model/`: `Invoice.xml` holds the Invoice
mapping with its JPQL named query and report, and `Customer.update_contact_write.yaml` is the write on Customer.
The queries, reports and write started as YAML in `queries/`, `reports/` and `writes/`, and were moved with
`persidom migrate`.

The answers in this first history are those of the rehearsed
[Chinook from-scratch walkthrough](https://github.com/djclarke/Persidom-MCP/blob/main/samples/chinook/from-scratch/README.md),
replayed with the runtime, not a live conversation.

## Two ways to run it

- **[Hosted](#run-it-hosted) (recommended).** One server that MCP clients call over HTTP, each person signed in with
  OAuth. Only the server has the database account; a support agent's sign-in decides whether they may correct a
  customer's contact details. Here it runs in Docker on your machine, with a Keycloak for the sign-in.
- **[Direct](#run-it-directly).** The client starts the server on your machine, connected straight to the database, from
  the JAR or as a Claude Desktop extension. Nothing to host, but everyone who runs it needs a database account.

[Which one to choose](https://github.com/djclarke/Persidom-MCP/blob/main/docs/connecting-clients.md#which-one-to-choose) has more. Both start with the same build.

## Build it

You need Java 21, Maven, curl, Docker for the hosted server, and PostgreSQL with
stock Chinook and its two accounts. Persidom MCP is not in any Maven repository, so first put the runtime this
definition pins into your local Maven repository. This downloads it from its GitHub Release, checks it against the
release's `SHA256SUMS`, and installs it:

```sh
etc/install-runtime.sh
```

> **Incubator project.** The pinned runtime, `0.1.0`, is a public
> [release](https://github.com/djclarke/Persidom-MCP/releases/tag/v0.1.0) of an incubator project:
> commands and formats can still change, and there is no support. The download needs no sign-in.

Load the database from a clone of [Persidom-MCP](https://github.com/djclarke/Persidom-MCP) (the setup script
lives with its Chinook sample):

```sh
PGHOST=localhost sh samples/chinook/db/setup-postgresql.sh --stock
```

Then build the server in this repository. There is no code; each Maven phase runs the runtime JAR:

```sh
CHINOOK_DB_PASSWORD=reader mvn package
```

| Phase | What it does |
|---|---|
| `process-resources` | Copies the pinned runtime to `target/persidom-mcp-server.jar` and the PostgreSQL driver to `mcp/support-desk/drivers/` |
| `test` | `--validate`: loads the definition and checks every tool against the database (`-DskipTests` skips it) |
| `package` | Packages it in `target/packages/`: `chinook-0.1.0-image/`, the files of the hosted server's container image; `chinook-0.1.0.jar`, one file with runtime, definition and driver; and `chinook-0.1.0-<platform>.mcpb`, a desktop extension with its own Java runtime |

The database URL defaults to `jdbc:postgresql://localhost:5432/chinook`; set `CHINOOK_DB_URL` for another server.

## Run it hosted

```sh
CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support \
  docker compose -f hosted/chinook/compose.yaml up -d --build
```

This builds the server's image and starts it beside [Keycloak](https://www.keycloak.org), on `127.0.0.1` only. The
server uses the `mcp_support` account, which may correct contact details, and Keycloak decides which callers may:

| Sign in as | Password | Gets |
|---|---|---|
| `reader` | `reader` | The seven read tools |
| `writer` | `writer` | Those and `update_customer_contact` |

Connect any MCP client on this machine to `http://localhost:8080/mcp` with the client ID `mcp-client`. With Claude Code:

```sh
claude mcp add --transport http --client-id mcp-client chinook http://localhost:8080/mcp
claude mcp login chinook        # opens the browser
```

Then ask, for example, "Which genres sold best in 2025?". `docker compose -f hosted/chinook/compose.yaml logs mcp` shows
an audit line per call with the caller's Keycloak user ID, and `down` in place of `up -d --build` stops both.

- **PostgreSQL on this machine** is `host.docker.internal` for a container, and the Compose file uses that. For a
  database elsewhere, set `DOCKER_DB_URL` to its JDBC URL. On a Mac with Colima,
  PostgreSQL needs no change. On Linux it must accept connections from Docker's network (`listen_addresses` and
  `pg_hba.conf`).
- **These passwords are public** and Keycloak runs in development mode: this setup is for your own machine. In
  production the same image runs behind HTTPS with your own identity provider, set in `MCP_PUBLIC_URL` and
  `MCP_OAUTH_ISSUER` ([Remote HTTP with OAuth](https://github.com/djclarke/Persidom-MCP/blob/main/docs/remote-http-oauth.md)).
- `hosted/chinook/` and the `transport` section of `persidom.yaml` were written by `persidom repo hosted`
  ([Host it, and try it in Docker](https://github.com/djclarke/Persidom-MCP/blob/main/docs/your-repository.md#5-host-it-and-try-it-in-docker)), which is newer
  than the pinned `0.1.0`. What it wrote runs with `0.1.0`.

## Run it directly

With any MCP client over stdio, read-only:

```sh
CHINOOK_DB_PASSWORD=reader java -jar target/packages/chinook-0.1.0.jar
```

With `CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support`, the `update_customer_contact` write works too.

### Install it in Claude Desktop

The `.mcpb` needs no Java and no configuration file. In Claude Desktop, open **Settings → Extensions**, choose
**Install Extension** and pick `target/packages/chinook-0.1.0-<platform>.mcpb`. It asks for the database URL, user and
password, and keeps the password in the system's credential store. **Allow changes** is off until you turn it on.
Leave the three `MCP_...` settings as they are: they are for the hosted server, and releases after `0.1.0` no longer ask
for them here.

The build makes the file for the machine it runs on. For other people's machines, name their platforms; for a build
that should not make it, skip it:

```sh
mvn package -DskipTests -Dmcpb.targets=macos-aarch64,windows-x64
mvn package -DskipTests -Dmcpb.skip=true
```

The first build for a platform downloads its Eclipse Temurin runtime from Adoptium and checks it; later builds use the
copy in `~/.persidom/runtimes`. More in
[Packaging](https://github.com/djclarke/Persidom-MCP/blob/main/docs/packaging.md#desktop-bundle-mcpb).

## Test it

`mcp/support-desk/tests/` holds the definition's
[tests](https://github.com/djclarke/Persidom-MCP/blob/main/docs/testing-a-definition.md): each one calls tools as an
agent would and checks the JSON that comes back, so a model edit, a change to the database or a runtime upgrade
that changes what agents see fails a test instead of reaching an agent.

| Test | What it checks |
|---|---|
| `sales-reports` | `report_sales_by_country` and `report_sales_by_genre` for 2025: USA first with 16 invoices and 85.14, Rock first with 176 copies; the columns of each row |
| `customer-purchases` | `query_customer_purchases` for Almeida: the latest invoice with its lines, tracks and albums, in that shape; no rows for an unknown name |
| `customer-lookup` | `find_entity` for customer 1 with their support rep, without the fax numbers and birth dates the model removed; `NOT_FOUND` for a missing customer |
| `update-contact` | `update_customer_contact` with the email read as `expected`, then a second change from the same read: a `CONFLICT` that says to read the customer again |

Stock Chinook never changes, so the reports' totals are exact. Each test runs in one database transaction that is
rolled back, so the contact write leaves the customer as it was and the tests can run again and again. Run them
against a test copy of the database, as here, never production.

```sh
CHINOOK_DB_PASSWORD=reader \
  java -jar target/persidom-mcp-server.jar --definition mcp/support-desk --test   # mcp_reader: 3 pass, 1 skipped
CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support \
  java -jar target/persidom-mcp-server.jar --definition mcp/support-desk --test   # all 4 pass
```

With the read-only `mcp_reader` account, `update-contact` is reported as skipped (the account may not make the
change), not failed. Add `--test-report target/persidom-tests` for JUnit XML, or name tests to run only those.
Tests are not part of the package or of the definition's fingerprint: they check what is served without changing it.

`--test` arrived in Persidom MCP after the pinned `0.1.0`, so run these with a runtime that has it (a development
build, or the next release). When the pin moves to that release, the `test` phase runs `--test` after `--validate`,
as [`repo build-file`](https://github.com/djclarke/Persidom-MCP/blob/main/docs/your-repository.md#4-test-and-package-with-maven)
writes it.

## Which Persidom MCP it needs

`pom.xml` names the runtime this definition was built and tested with (`persidom-mcp.version`, now
the release `0.1.0`), and `mvn package` copies exactly that version out of your local Maven repository, where
`etc/install-runtime.sh` puts it. There is no code to compile and no clone is needed for the runtime. Earlier commits
pinned `0.1.0-SNAPSHOT` built from a clone, so their `Runtime` trailer also records the Persidom-MCP commit
(`2ff0344`). The roadmap proposes moving the pin into the descriptor itself, so the runtime can refuse an older
version (D7, D8,
[3.6.2](https://github.com/djclarke/Persidom-MCP/blob/main/design/server-definition.md#362-which-runtime-a-definition-needs)).
Upgrading is a commit that changes the version and passes `--validate` again.
