# cachebox

A concurrent, in-memory key-value store with TTL and LRU eviction, written in modern C++17.

**Status:** 🚧 In active development — see [Roadmap](#roadmap).

---

## Overview

`cachebox` is a portfolio project: a small Redis-style cache server built from sockets up to learn C++ concurrency primitives, data-structure design, and protocol parsing. It is intentionally narrow in scope — `SET`, `GET`, `DEL`, `EXPIRE`, and friends, served over TCP — but the implementation aims for correctness under contention and clear, defensible design choices.

## Goals

- Build a correct, thread-safe in-memory store in modern C++17.
- Implement **O(1) LRU eviction** with a hash map + intrusive doubly-linked list.
- Support concurrent clients via a small reactor + worker model.
- Use `std::shared_mutex` for reader/writer locking, with measured contention behavior.
- Define a simple text protocol (RESP-inspired) and parse it incrementally.
- Provide a CLI client and a benchmark harness so design choices can be defended with numbers.

## Features

### Current (MVP)

- Commands: `SET`, `GET`, `DEL`, `EXPIRE`, `TTL`, `PERSIST`, `EXISTS`, `KEYS` (with glob), `INFO`
- TTL-based expiry (lazy on access + periodic active expiration)
- LRU eviction triggered when `maxmemory` is exceeded
- Reader/writer locking via `std::shared_mutex`
- TCP server with multi-client support
- Custom text protocol (see [Protocol](#protocol))
- CLI client (`cachebox-cli`)
- `INFO` command exposing hit rate, eviction count, memory usage

### Planned

- Append-only-file (AOF) persistence with configurable fsync policy
- Snapshot (RDB-style) save/load
- Pub/sub for simple channels
- Configurable eviction policies: LRU, LFU, random
- Authentication (`AUTH` command + password)
- Sharded-store variant (lock per shard) with contention comparison

### Out of scope (for now)

- Clustering / sharding across nodes
- Replication
- Lua scripting

## Architecture

```
   client ---+
             |
   client ---+--> [TCP acceptor] --> [worker pool]
             |                          |
   client ---+                          v
                                +---------------+
                                |  Store core   |
                                |  hashmap +    |
                                |  LRU list +   |
                                |  shared_mutex |
                                +-------+-------+
                                        |
                                        v
                                +---------------+
                                |  Expiration   |
                                |  reaper       |
                                |  (periodic)   |
                                +---------------+
```

### Core data structure

```
   hashmap<key, Node*>           intrusive doubly-linked list
   ┌─────────────────┐           (MRU at head, LRU at tail)
   │ "foo" -> Node*  │ ────┐     head ←→ N1 ←→ N2 ←→ ... ←→ Nk ←→ tail
   │ "bar" -> Node*  │ ────┼───>  ↑                              ↑
   │ "baz" -> Node*  │ ────┘
   └─────────────────┘            each Node carries:
                                    value, expiry_ts, prev/next pointers
```

- `GET` is O(1): hash lookup + splice node to head.
- `SET` is O(1): hash insert + push to head; evict tail if over `maxmemory`.
- `DEL` is O(1): hash lookup + unlink.

### Design notes

- **Why an intrusive list?** Avoids allocating a separate list node per cache entry — the linked-list pointers live inside the value node, saving an allocation and a likely cache miss per access.
- **Why one global `shared_mutex` (for now)?** Simpler to reason about while learning. The benchmark harness will show where contention bites, and the next iteration shards the store into N independently-locked buckets so we can compare the two empirically.
- **Lazy + active expiry:** keys are checked for expiry on access; a background reaper periodically samples the keyspace and evicts expired keys, bounding the worst-case memory overhang.
- **No allocations on the read path** beyond the response buffer — `GET` returns a `string_view` into the stored value, copied only when writing to the client socket.

## Protocol

Simple line-based text protocol (newline-terminated). Loosely RESP-inspired but stripped down.

```
> SET foo "hello world" EX 60
OK

> GET foo
"hello world"

> TTL foo
(integer) 58

> EXPIRE foo 5
OK

> DEL foo
(integer) 1

> GET foo
(nil)
```

### Wire format

- **Command:** `CMD arg1 arg2 ...\n`
- **Arguments containing spaces** are double-quoted: `"hello world"`. Backslash-escape for embedded quotes.
- **Responses** are typed:
  - `OK`
  - `(nil)`
  - `(integer) N`
  - `(error) <message>`
  - `"<string>"`

A formal grammar lives in `docs/protocol.md`.

## Build

**Requirements**

- Linux or macOS
- C++17 compiler — tested with GCC 11+ and Clang 14+
- CMake 3.20+

```bash
git clone https://github.com/I-PMAN/cachebox.git
cd cachebox
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Run tests:

```bash
ctest --test-dir build --output-on-failure
```

Run benchmarks:

```bash
./build/benchmarks/cachebox_bench
```

## Usage

Start the server:

```bash
./build/cachebox --port 6390 --maxmemory 128mb
```

In another terminal:

```bash
./build/cachebox-cli --port 6390
> SET greeting "hi"
OK
> GET greeting
"hi"
> INFO
hits: 1
misses: 0
keys: 1
memory: 64 B
evictions: 0
```

## Performance

Benchmarked with the included harness against `cachebox` running on a 4-core Linux VM. Workload: 50/50 `SET`/`GET` on 1 million keys with 64 client connections.

| Operation | Throughput (ops/sec) | p99 latency |
|-----------|----------------------|-------------|
| SET       | _TBD_                | _TBD_       |
| GET       | _TBD_                | _TBD_       |
| Mixed     | _TBD_                | _TBD_       |

A sharded-store comparison (lock per shard vs single global lock) will be published alongside.

## Project Structure

```
cachebox/
├── include/cachebox/      # public headers
├── src/
│   ├── core/              # store, lru, expiry
│   ├── net/               # tcp server, protocol parser
│   ├── commands/          # command handlers
│   └── persistence/       # AOF (planned)
├── cli/                   # cachebox-cli client
├── tests/                 # GoogleTest unit tests
├── benchmarks/            # GoogleBenchmark microbenchmarks
└── CMakeLists.txt
```

## Roadmap

- [x] Project scaffolding, CMake, CI
- [ ] Hash map + intrusive LRU list (single-threaded)
- [ ] TCP server + protocol parser
- [ ] Command handlers: `SET` / `GET` / `DEL` / `EXISTS`
- [ ] TTL: `EXPIRE` / `TTL` / `PERSIST` + lazy expiry
- [ ] Active expiry reaper
- [ ] `shared_mutex` concurrency
- [ ] CLI client
- [ ] `INFO` command + basic stats
- [ ] Benchmark harness + first numbers in this README
- [ ] AOF persistence
- [ ] Sharded-store variant + contention comparison
- [ ] RDB-style snapshots

## Why I'm Building This

I'm a backend engineer transitioning from Python/Django to C++ and systems-level work. `cachebox` is one of two portfolio projects I'm using to build deep familiarity with modern C++ — the other is [zephyr-http](https://github.com/I-PMAN/zephyr-http), a multithreaded HTTP server.

Feedback and design critique are very welcome — please open an issue.

## License

MIT
