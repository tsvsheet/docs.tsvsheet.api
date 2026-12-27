---
title: tsvsheet.api
---

**tsvsheet.api** is the sheet API for [tsvsheet](https://github.com/tsvsheet/tsvsheet), as a Go module. The command `tsv serve api` of [tsvsheet.go](https://github.com/tsvsheet/tsvsheet.go) uses it to serve a directory of `.tsvt` spreadsheets over HTTP. A client edits a sheet with small semantic operations instead of the whole file. The client can also watch the sheet change, and read its computed values. The engine is [go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet), as in every other frontend.

- Source: [tsvsheet/tsvsheet.api](https://github.com/tsvsheet/tsvsheet.api)
- Engine: [tsvsheet/go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet)
- Language: [tsvsheet/tsvsheet](https://github.com/tsvsheet/tsvsheet)

## Start a server

```console
tsv serve api --root ./sheets
```

The server binds `127.0.0.1:8787`. The server has no TLS and no authentication, so it refuses an address that other computers can reach. `--max-cells` caps the resources any one sheet may use. `--no-compute` serves the document plane only.

A Go program can compose the same server:

```go
documents, err := store.Open(store.RootDir("./sheets"), tsvsheet.DefaultLimits())
handler := api.NewHandler(api.Config{Port: documents, Logger: logger, ComputeEnabled: api.WithComputePlane})

err = server.RequireLoopback("127.0.0.1:8787")
listener, err := net.Listen("tcp", "127.0.0.1:8787")
err = server.Serve(ctx, listener, server.LoopbackOnly(handler))
```

`Serve` stops when `ctx` ends: change feeds end at once, and other requests get 5 seconds to finish. `LoopbackOnly` refuses a request whose `Host` header names another computer. Without it, a web page that points its own name at `127.0.0.1` can read and change the sheets.

## One URL per document

Every document under `--root` is one resource; the HTTP method and media types select the action.

| Request | Meaning |
| --- | --- |
| `GET /budget.tsvt` | the source document (`application/vnd.tsvsheet.doc+tsv`) |
| `POST /budget.tsvt` | apply an edits batch (`application/vnd.tsvsheet.edits+tsv`) |
| `PUT /budget.tsvt` | replace or create the whole document |
| `DELETE /budget.tsvt` | delete the document |
| `GET /budget.tsvt` with `Accept: text/event-stream` | subscribe to the change feed |
| `GET /budget.tsvt` with `Accept: application/vnd.tsvsheet+tsv` | the whole computed grid (also `text/tab-separated-values`, `text/csv`) |
| `GET /budget.tsvt!B7` | one computed cell; ranges (`!A1:C10`) serve row, column, or range shapes (also `text/tab-separated-values`, `text/csv`) |

The source has a strong `ETag`, the SHA-256 of its canonical bytes. A mutation names that `ETag`. Each computed rendering has an `ETag` of its own, except when the sheet uses `volatile()`. A read with `If-None-Match` gets `304 Not Modified` while its `ETag` still holds. Every response has a `Tsvsheet-Capabilities` header naming what the deployment serves (`edits, events, compute`). Errors are `application/problem+json`. For an internal error, the server log holds the cause and the response does not.

A formula can compute a value that holds a TAB or a line break. TSV has no form for such a value. The server then answers with `text/csv` if the client accepts it, and with `406 Not Acceptable` if not.

## Edit without sending the sheet

An edits batch is a TSV document: one operation per line, addressed in the sheet's own A1 notation. `setCell`, `insertRow`, `deleteRow`, `insertCol`, `deleteCol`, `duplicateRow`, `duplicateCol`, `fill`, and `paste` cover the whole edit surface. A batch applies as a whole. If the server refuses one line, the sheet stays as it was.

```console
rev=$(curl -sI http://127.0.0.1:8787/budget.tsvt | grep -i etag | cut -d'"' -f2)
printf 'setCell\tB7\t=sum(B1:B6)\n' |
    curl -X POST --data-binary @- \
      -H 'Content-Type: application/vnd.tsvsheet.edits+tsv' \
      -H "If-Match: \"$rev\"" \
      http://127.0.0.1:8787/budget.tsvt
```

Mutations require `If-Match`: a stale revision is `412 Precondition Failed`, so two writers can never silently overwrite each other. A batch may also carry its own `#.base <revision>` line — the same conditional check, readable in the batch itself. `Idempotency-Key` makes retries safe: a replayed batch returns its original result, also when the first copy is still in progress. The server holds the results of the newest 1,024 keyed batches until it stops.

## Watch a sheet change

The change feed is Server-Sent Events. Each applied batch arrives as a `changed` event with its operations and the two revisions around them. A server with the compute plane also sends a `computed` event with the cells whose values changed. The events of a document are in the order of its changes.

Open the feed first and read the document after that, so no change falls between the two. Reconnect with `Last-Event-ID` to replay missed events. The server sends `reset`, and the client refetches, in each of these cases:

- The replay window does not hold the event of the `Last-Event-ID`, for example after a restart of the server.
- A `PUT` replaced the document.
- A changed value holds a TAB or a line break, so a `computed` event has no form for it.

```text
id: K5ZQ…-42
event: changed
data: #.base	9f2c…
data: #.rev	3ab9…
data: setCell	B7	=sum(B1:B6)

id: K5ZQ…-43
event: computed
data: #.rev	3ab9…
data: B7	270
```

## Sheets that read sheets

Computed responses use the tsvsheet vendor media types, which the language's `IMPORT*` functions request. Any other sheet can import what this server computes:

```text
=importcell("https://sheets.example/budget.tsvt!B7")
```

A server without the compute plane answers a request for values with `406 Not Acceptable`. The server does not send the formulas, so an importer cannot mistake source text for data.

## Editing from Go, local or remote

The interface `document.Port` states the whole document plane: read a document, apply an edits batch, replace or create it, delete it. Two implementations satisfy it. `store` edits files in place with no server anywhere, and `client` speaks to a server over HTTP. A program that can edit a local sheet can edit a remote one with the other implementation.

```go
// Embedded: no listener, no HTTP, just files under a confined root.
port, err := store.Open(store.RootDir("./sheets"), tsvsheet.DefaultLimits())

// Remote: the same operations against a running server.
port := client.New("https://sheets.example", nil)

snap, err := port.Get(ctx, "budget.tsvt")
applied, err := port.Apply(ctx, "budget.tsvt", batch, snap.Rev)
```

Every mutation carries the revision it expects, so a second writer gets a refusal and cannot silently overwrite the first. Both implementations return the same errors: `document.ErrMissing`, `ErrPrecondition`, `ErrExists`, `ErrSyntax`, and the engine's own for a refused batch. The `client` adds `document.ErrUnavailable` when it cannot reach the server, or when an answer does not verify. A path that is not a clean relative name inside the namespace reads as missing. The error does not tell whether such a file exists.

A test proves that the two are interchangeable. The `conformance` package is one table of behaviours for every implementation. The test of a new port calls `conformance.Run` with a function that opens the port over given documents.
