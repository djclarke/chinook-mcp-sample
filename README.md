# chinook-mcp-sample

An [EclipseLink MCP](https://github.com/djclarke/eclipselink-mcp) server definition for a support desk over stock
[Chinook](https://github.com/lerocha/chinook-database) in PostgreSQL, generated into its own repository one step at a
time. It is the worked example of a **definition repository**
([server-definition 3.6](https://github.com/djclarke/eclipselink-mcp/blob/main/design/server-definition.md#36-generating-into-a-git-repository)):
the definition lives in `mcp/support-desk/`, and the git history is the design record.

EclipseLink MCP is an incubator project, independent and not an official Eclipse Foundation or EclipseLink project,
so commands and formats can still change.

## Read the history

Each commit is one step the user accepted, and its message records what the skill asked, what the user answered,
what was applied and what was checked
([decision R](https://github.com/djclarke/eclipselink-mcp/blob/main/design/decisions.md#r-decisions-are-recorded-in-the-commits)).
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

The answers in this first history are those of the rehearsed
[Chinook from-scratch walkthrough](https://github.com/djclarke/eclipselink-mcp/blob/main/samples/chinook/from-scratch/README.md),
replayed with the runtime, not a live conversation.

## Run it

You need Java 21, PostgreSQL with stock Chinook and its two accounts, and the PostgreSQL JDBC driver. From a clone
of [eclipselink-mcp](https://github.com/djclarke/eclipselink-mcp):

```sh
mvn -q package -DskipTests
PGHOST=localhost sh samples/chinook/db/setup-postgresql.sh --stock
mvn -q dependency:copy -Dartifact=org.postgresql:postgresql:42.7.4 \
  -DoutputDirectory=<this repo>/mcp/support-desk/drivers
```

Then, read-only:

```sh
CHINOOK_DB_PASSWORD=reader java -jar target/eclipselink-mcp-server-0.1.0-SNAPSHOT.jar \
  --definition <this repo>/mcp/support-desk --validate
```

With `CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support`, the `update_customer_contact` write works too.
Drop `--validate` to serve it to any MCP client over stdio. The database URL defaults to
`jdbc:postgresql://localhost:5432/chinook`; set `CHINOOK_DB_URL` for another server.

## Which EclipseLink MCP it needs

This definition was built and checked with the runtime `0.1.0-SNAPSHOT` from eclipselink-mcp commit `2ff0344`, as
each commit's `Runtime` trailer says. Today a definition names only its format (`apiVersion: eclipselink-mcp/v1`),
so it runs on whichever runtime starts it. Pinning the runtime release in the descriptor, with CI and packaging
using exactly that release, is proposed as roadmap D7 and D8
([3.6.2](https://github.com/djclarke/eclipselink-mcp/blob/main/design/server-definition.md#362-which-runtime-a-definition-needs)).
