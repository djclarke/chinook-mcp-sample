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

You need Java 21, Maven, the [GitHub CLI](https://cli.github.com) signed in (`gh auth login`), and PostgreSQL with
stock Chinook and its two accounts. EclipseLink MCP is not in any Maven repository, so first put the runtime this
definition pins into your local Maven repository. This downloads it from its GitHub Release, checks it against the
release's `SHA256SUMS`, and installs it:

```sh
etc/install-runtime.sh
```

> **Stand-in while the release is a draft.** The pinned runtime, `0.1.0-alpha.1`, is a draft GitHub Release that
> only eclipselink-mcp committers can see, so the download needs your own `gh` sign-in with access to that repository.
> This rehearses the release before it is public
> ([RELEASING.md](https://github.com/djclarke/eclipselink-mcp/blob/main/RELEASING.md)). Once it is published, the
> same script works for anyone.

Load the database from a clone of [eclipselink-mcp](https://github.com/djclarke/eclipselink-mcp) (the setup script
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
| `process-resources` | Copies the pinned runtime to `target/eclipselink-mcp-server.jar` and the PostgreSQL driver to `mcp/support-desk/drivers/` |
| `test` | `--validate`: loads the definition and checks every tool against the database (`-DskipTests` skips it) |
| `package` | `package --as jar`: `target/packages/chinook-0.1.0.jar`, one file with runtime, definition and driver |

Run the result with any MCP client over stdio, read-only:

```sh
CHINOOK_DB_PASSWORD=reader java -jar target/packages/chinook-0.1.0.jar
```

With `CHINOOK_DB_USER=mcp_support CHINOOK_DB_PASSWORD=support`, the `update_customer_contact` write works too.
The database URL defaults to `jdbc:postgresql://localhost:5432/chinook`; set `CHINOOK_DB_URL` for another server.
Definition tests (`--test`, roadmap T1) will run in the `test` phase once the runtime has them.

## Which EclipseLink MCP it needs

`pom.xml` names the runtime this definition was built and tested with (`eclipselink-mcp.version`, now
the release `0.1.0-alpha.1`), and `mvn package` copies exactly that version out of your local Maven repository, where
`etc/install-runtime.sh` puts it. There is no code to compile and no clone is needed for the runtime. Earlier commits
pinned `0.1.0-SNAPSHOT` built from a clone, so their `Runtime` trailer also records the eclipselink-mcp commit
(`2ff0344`). The roadmap proposes moving the pin into the descriptor itself, so the runtime can refuse an older
version (D7, D8,
[3.6.2](https://github.com/djclarke/eclipselink-mcp/blob/main/design/server-definition.md#362-which-runtime-a-definition-needs)).
Upgrading is a commit that changes the version and passes `--validate` again.
