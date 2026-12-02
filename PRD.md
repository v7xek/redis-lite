# redis-lite: product requirements

| | |
|:--|:--|
| **status** | draft |
| **owner** | vivek dhamale ([@v7xek](https://github.com/v7xek)) |
| **updated** | 2026-12-02 |

## 1. summary

redis-lite is a key-value server compatible with the redis wire protocol (resp), so the real redis-cli and client libraries can talk to it. it supports strings, lists, hashes, sets, key expiry, persistence with an append-only file, and pub/sub.

## 2. problem

databases feel like black boxes until you build one: protocol parsing, concurrency, expiry, durability, and what fsync actually costs.

## 3. goals

- pass a compatibility suite using redis-cli
- reach 50% of real redis throughput on get/set

## 4. non-goals

- clustering
- replication in v1
- lua scripting

## 5. users

- backend developers learning how databases work

## 6. user stories

- as a developer, i want to point my existing redis client at it so that i can test real code against it
- as an operator, i want data to survive a restart so that a crash doesn't lose everything

## 7. functional requirements

| id | requirement | priority |
|:--|:--|:--|
| FR-01 | resp parsing | P0 |
| FR-02 | string commands | P0 |
| FR-03 | lists, hashes, sets | P1 |
| FR-04 | expiry | P1 |
| FR-05 | aof persistence | P1 |
| FR-06 | pub/sub | P2 |
| FR-07 | replication (v2) | P2 |

<sub>P0 = needed for the first usable version · P1 = next · P2 = later</sub>

## 8. non-functional requirements

| id | requirement |
|:--|:--|
| NFR-01 | handles 1000 concurrent connections |
| NFR-02 | aof replay restores state exactly |

## 9. success metrics

- ops/sec vs redis
- p99 latency
- commands supported

## 10. milestones

| milestone | scope |
|:--|:--|
| m1, ping | resp, tcp server |
| m2, strings | get/set, expiry |
| m3, types | lists, hashes, sets |
| m4, durable | aof, replay |
| m5, pub/sub | channels |

## 11. risks

| risk | mitigation |
|:--|:--|
| lock contention on one big map | shard the keyspace |

## 12. open questions

- single-threaded event loop like redis, or sharded locks?
