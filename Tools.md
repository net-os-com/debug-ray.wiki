# Tools

Three panels that reach into a running container: run an artisan command,
tail the logs, or compare the database with the search engine. All of them go
over `docker exec` and none of them need anything installed in your
application.

Like [[Tinker]], they run over IPC only. The ray server binds `0.0.0.0` so
containers can post to it, and the same route there would hand command
execution to anything on the network.

## Artisan

The command list is read from `artisan list --format=json` — around 250
commands in a Laravel application — and each form is built from the definition
Symfony already publishes, so arguments and options are never hand-maintained
here. The exact command line is shown above the output.

Two flags always go along. `--no-interaction`, because several commands stop to
ask for confirmation and a prompt nobody can answer is a stream that hangs
until it is killed. And `--ansi`, because Symfony turns colour off when it sees
no terminal, while the console pane wants it on.

**Commands that throw data away ask once before they run.** That covers
`migrate:fresh`, `migrate:refresh`, `migrate:reset`, `migrate:rollback`,
`db:wipe`, `queue:flush`, `queue:forget`, `scout:flush`, `cache:forget`,
`tenants:migrate-fresh`, `tenants:rollback`, `tenants:seed`, `model:prune` and
`schema:dump`. Nothing is blocked — sometimes `migrate:fresh` is exactly what
you want — but it takes a second click.

Stopping a run frees the app, not the container: `docker exec` has no remote
cancel, so whatever it started keeps going.

## Logs

A live tail through [Pail](https://laravel.com/docs/logging), filtered by level
or by text. It starts on your say-so rather than on opening the panel: a tail
is a process in somebody's container, and one that starts because a tab was
clicked is one nobody remembers is running. It keeps running while you look at
other views.

The tail is started with `--timeout=0`; Pail otherwise stops by itself after an
hour, which for a tail you left open reads as the logs having gone quiet.

## Scout

What the database holds, next to what the search engine has, per model. The
panel picks a tenant and checks as soon as you open it.

Under multi-database tenancy both sides are per tenant — the rows live in that
tenant's database and the index name is derived from it — so the tenant picker
is not optional. Reimporting therefore runs through `tenants:run`, because the
index a model writes to is decided by the tenant active while it runs.

Two things the numbers would otherwise get wrong:

- **The count is the engine's own tally**, not a search result. A search
  reports `estimatedTotalHits`, which Meilisearch caps at `maxTotalHits` — a
  default of 1000 — so an index holding five thousand documents reads as
  exactly one thousand, and every large model looks catastrophically behind.
- **Two models writing to one index** are marked `shared` and given no
  difference at all. Neither count is wrong; they are simply not counting the
  same thing.

A model whose table is missing on the chosen connection reports that rather
than disappearing from the list, and the count of such rows is stated above the
table. On the central connection of a multi-database application that will be
most of them, which is why the panel does not start there.
