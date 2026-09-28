# Requests

One row per finished HTTP request, sent by
[net-os/laravel-netos-debug](https://github.com/net-os-com/laravel-netos-debug)
as a single `netos_request` payload carrying that request's whole Debugbar dump.

Those payloads never show up in the [[Stream]] — one request would bury a
hundred log lines — and the local API leaves them out of its default listing for
the same reason, though `get_ray_event` still returns one by id.

The Cache tab, the authenticated-user card and the Mail tab need
`net-os/laravel-netos-debug` **0.2 or later**: debugbar leaves those collectors
off, and the package is what turns them on.

## The list

The last 100 requests, newest first. Search matches the method and the path; the
pills narrow to errors (status 400 and up), slow requests (200 ms and up) and
N+1 suspects.

**OPTIONS calls have their own pill and appear in no other filter.** A browser
sends more preflights than real calls and they carry no queries, so leaving them
in the list means scrolling past them to reach the request you meant.

## The header

Route, action, first three middleware, duration, memory and time, plus **Copy as
cURL**, which rebuilds the call.

Replay is deliberately disabled: replaying needs the application to accept it,
which a receiver cannot arrange on its own.

## Tabs

| Tab | What it shows |
|---|---|
| Queries | Every statement in the order it ran, with stats, duplicate and slow filters, a bindings toggle, and per-query bindings, backtrace and `EXPLAIN` |
| Timeline | Debugbar's measures as nested bars against the request's own duration |
| Route | Route, middleware stack, query parameters, request headers and Context |
| Events | Every event with its listeners, repeats folded into a count |
| Request | Response headers, session and authenticated user |
| Cache | Hits, misses, writes and forgets, per key and store |
| Mail | Every message sent, with recipients and body; HTML is shown as source, never rendered |
| Jobs | A placeholder; that collector is not read yet |

Durations are whole milliseconds, switching to seconds past 1000 ms, everywhere.

## N+1 is derived rather than flagged

A statement counts as repeated when the same SQL runs from the same source line
more than once, so the banner can name the worst offender and its count.

When Debugbar drops every frame of a query's backtrace the source is missing;
the warning is then worded without one rather than suppressed.

## EXPLAIN is off by default

It runs extra queries against your database, so it stays opt-in.
`NETOS_DEBUG_EXPLAIN_QUERIES=true` turns it on, capped per request by
`max_explained_queries` (25). A full scan (`type` is `ALL`) or a filesort is
coloured in the output, since that is what you came to find.

## Route versus Request

The Route tab holds what the *request* carried and the Request tab what came
back, rather than splitting along Laravel's own naming. Cards with nothing in
them are dropped, so a request without Context leaves no hole in the wall.

## Timeline

Bars appear only for collectors whose own `timeline` option is on; the Laravel
package turns it on for queries. Spans are nested by containment, because
Debugbar records no parent id to nest them by.
