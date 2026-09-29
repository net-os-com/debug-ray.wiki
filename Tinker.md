# Tinker

Runs PHP inside one of your running Docker containers and shows what comes back,
the way Tinkerwell does.

Nothing is installed in your application: the code is written to `docker exec`
on standard input, so there is no endpoint, no package and no route. That also
means Tinker only ever runs over IPC inside the app — never over the ray server,
which binds `0.0.0.0` and would otherwise hand code execution to the network.

## Running

Pick a container, optionally pick a tenant, and press **Run**, **⌘ Enter** or
**⌘ R**. Each run boots the framework, which costs about a second before your
code starts; the timing in the header measures your code, not the boot.

A run is stopped after 30 seconds. That frees the app, not the container —
`docker exec` has no remote cancel, so whatever you started keeps going.

### You do not need to write `return`

The last expression is what you get back, as in Tinkerwell. This works on
statements rather than lines, so a fluent chain spanning four lines is treated
as one expression. Statements that are not expressions — `echo`, `throw`, a
`foreach` block — are left alone.

### Tenants

The picker lists whatever `config('tenancy.tenant_model')` returns, so it works
in any application using stancl/tenancy. Choosing one initialises it before your
code runs; **Central** leaves tenancy alone. Without this you never quite know
which database you are talking to.

## Output

The value comes back as a tree you can fold. Eloquent models are trimmed to the
six fields that say what the record is — connection, table, attributes,
relations, exists, wasRecentlyCreated — because reflecting the whole model
yields forty-odd framework properties and buries the data. Laravel's own `dd()`
trims the same way.

Everything the snippet printed appears above the value: `echo`, `dump()`,
`var_dump()`, anything written to standard output. Each `dump()` starts on a
line of its own, and its source is rewritten to the line in *your* snippet.

`dd()` and `exit()` work: the run stops, but what it printed is still shown.

Exceptions come back with their class, message, trace, and — when they were
raised by the snippet itself — the line in the snippet. Syntax errors report the
snippet's own line number too.

`EXPLAIN` is not run here; that belongs to the [[Requests]] view.

## Finding things in the output

**Find in output** marks every occurrence and opens the branches holding one,
so a hit buried in a collapsed model comes into view. Enter walks the matches
and shift-enter walks back; the pane scrolls to whichever one you are on.

Clearing the box puts the tree back exactly as you had collapsed it — the
search borrows the shape, it does not take it over.

## Snippets

Saved in the app's user data, not in your project, so they follow you across
checkouts. The list searches names and code, since you tend to remember what a
snippet did rather than what you called it.

Drafts are not saved. What is on disk is what you saved, so the dot next to a
name means the same thing after a restart as it did before.

Each snippet remembers the container and tenant it was written against, so
opening one puts you back where it ran. The container is stored by name rather
than by id, because every `docker compose up` mints new ids. A snippet with no
stored tenant falls back to Central instead of inheriting the last one you
used: a leftover tenant means querying the wrong database.

## Class-name completion

Type a capitalised name and the editor offers matching classes, read from
Composer's PSR-4 roots and classmap — around sixteen thousand in a typical
Laravel application, scanned once per container.

Accepting one writes `use App\Models\User\User;` into the snippet. The snippet
therefore stays PHP you could paste into your editor; nothing is resolved behind
your back at run time.

Ranking matters more than it sounds. `User` has nine candidates in a Laravel
application, and the one you meant is neither first alphabetically nor first in
Composer's order. Matches are ordered by how close the name is to what you
typed, then by namespace, with your own `App\` ahead of the framework and the
framework ahead of the rest.

If the short name is already imported from a different class, the fully
qualified name is inserted at the cursor instead — you get the class you picked
rather than the one that happened to be imported.

Nothing is suggested after `->` or `::`, inside a string or a comment, or for
words starting with a lower case letter.
