# Feed Dragon plugin contract

Status: draft for review. Interfaces are written in TypeScript notation as a
neutral way to show shapes; the implementation language is not yet chosen.

## Goal

Feed Dragon reads from anything and writes to anything. The host (the engine
that runs feeds) depends only on the contracts below. Supporting a new system
means writing one driver and registering it. The host contains no
per-backend and no per-OS branching.

## The pieces

```
Source ──bytes/rows──▶ Codec.decode ──Record──▶ [Transform…] ──Record──▶ Codec.encode ──▶ Sink
   ▲                                                                                      │
   └──────────────── commit(position) only after the sink confirms flush ◀───────────────┘
```

A **feed** is one or more sources, zero or more transforms, and one or more
sinks. Many sources into one sink is aggregation; one source into many sinks
is dissemination.

Transport and format are separate contracts. A file, a web page and a message
body all carry bytes; JSON, CSV, NDJSON and RSS are ways to read those bytes.
Keeping them apart means N transports and M formats cost N + M drivers, not
N × M.

## Record: the one shape the host understands

```ts
interface Record {
  id: string;            // stable per source item; sinks use it to dedupe
  key?: string;          // partition / routing / upsert key
  time: string;          // RFC 3339 UTC, event time if known, else read time
  meta: { [k: string]: string };  // normalized headers: source, content-type, …
  body: Value | Bytes;   // structured after decode, raw before
  position: Position;    // opaque cursor issued by the source
}
```

`Position` is opaque to the host: a byte offset for a file, an ETag or
last-seen item id for a website, a primary key or LSN for a database, a
sequence number or delivery tag for a message server. The host only stores it
and hands it back.

## Source (4 members)

```ts
interface Source {
  open(config: Config, resumeFrom?: Position): Promise<void>;
  read(): AsyncIterable<Record[]>;      // batches; ends for bounded sources
  commit(upTo: Position): Promise<void>; // "everything up to here is safely delivered"
  close(): Promise<void>;
}
```

## Sink (4 members)

```ts
interface Sink {
  open(config: Config): Promise<void>;
  write(batch: Record[]): Promise<WriteResult>; // per-record accept / reject
  flush(): Promise<void>;               // durable when this resolves
  close(): Promise<void>;
}
```

## Codec (2 members)

```ts
interface Codec {
  decode(chunk: Bytes, meta: Meta): Record[];
  encode(records: Record[]): Bytes;
}
```

Sources and sinks that are already structured (databases, typed message
schemas) skip the codec and produce or accept `Value` bodies directly.

## Transform (1 member)

```ts
type Transform = (record: Record) => Record[];  // 0 = filter, 1 = map, n = split
```

## Capabilities are data, not methods

Each driver declares what it can do in a static descriptor. The contract does
not grow when a backend has a special feature.

```ts
interface Descriptor {
  scheme: string;                 // "file", "https", "postgres", "nats", "memory"
  role: "source" | "sink" | "codec";
  bounded: boolean;               // file = true, message subscription = false
  replayable: boolean;            // can resume from a stored Position
  idempotentWrites: boolean;      // sink dedupes on Record.id / key
  configSchema: Schema;           // validated before open()
}
```

The host uses these to decide behavior. For example, if a source is not
replayable the host warns that a crash can lose in-flight records; if a sink
is not idempotent the host states that redelivery can duplicate.

## Errors and events, normalized at the boundary

Drivers map native failures onto four kinds. Nothing native (HTTP status,
SQLSTATE, broker reply code, errno) crosses the contract except as text in
`detail`.

| Kind | Meaning | Host response |
|---|---|---|
| `Transient` | timeout, connection reset, 429/503, lock contention | retry with backoff |
| `Rejected` | this record is bad for this sink | dead-letter the record, continue |
| `Config` | bad credentials, missing table, unknown topic | stop the feed, report |
| `Fatal` | driver bug or unrecoverable state | stop the feed, report |

End of a bounded source is the iterator ending, not an error.

## Delivery guarantee

At-least-once. The host calls `source.commit(p)` only after every sink in the
feed has resolved `flush()` for all records up to `p`. A crash between flush
and commit causes redelivery, which idempotent sinks absorb using
`Record.id`. Checkpoints for sources that cannot store their own position
(files, websites) are kept by the host in its state directory.

## Registry

```ts
register(descriptor: Descriptor, factory: () => Source | Sink | Codec): void;
```

One registration per driver, looked up by `role` + `scheme`. A feed names its
endpoints by URI, so the four example flows are configuration only:

| Flow | Source | Sink |
|---|---|---|
| files → website | `file:///…/input/*.csv` | `https://example.org/api/items` |
| website → files | `https://example.org/feed.xml` | `file:///…/output/` |
| database → messaging | `postgres://…/orders` | `nats://…/orders.out` |
| messaging → messaging | `amqp://…/queue-a` | `kafka://…/topic-b` |

Drivers are constructed on registration lookup but connect only in `open()`,
so an unused or misconfigured driver costs nothing at startup.

## Mock driver and contract tests

`memory://` implements Source and Sink with the identical contract and is a
first-class driver, not a test stub. One shared contract test suite runs
against every driver, including `memory://`, on Windows, macOS and Linux:

- open / close are idempotent; close after a failed open is safe
- resume from a committed Position yields no record at or before it
- uncommitted records are redelivered after restart (replayable sources)
- write then flush makes records observable; same `id` twice yields one
  (idempotent sinks)
- each native failure maps to the right error kind
- a rejected record does not fail the rest of its batch

## Cross-platform rules

OS differences live inside drivers and one small platform module, never in
the host:

- paths are structured path values, never string-joined
- the file sink writes to a temp file and atomically replaces
- line endings are normalized by the codec
- state and config directories come from the platform module
  (`%LOCALAPPDATA%`, `~/Library/Application Support`, `$XDG_STATE_HOME`)

## Open questions

1. Implementation language and whether drivers load in-process only or also
   out-of-process (subprocess speaking NDJSON over stdio, which would let
   drivers be written in any language).
2. What "write to a website" means: POST to an HTTP API, generate static
   pages for publishing, or both. These are two different sinks.
3. Whether "read a website" includes HTML scraping or only structured
   endpoints (RSS/Atom, JSON APIs).
4. Whether any flow needs stronger than at-least-once delivery.
