<div align="center">

# redis-lite

**an in-memory key-value store that speaks the redis protocol**

![status](https://img.shields.io/badge/status-planning-e0af68?style=flat-square) ![next](https://img.shields.io/badge/next-m1-7aa2f7?style=flat-square) ![license](https://img.shields.io/badge/license-mit-9ece6a?style=flat-square)

</div>

## the idea

redis-lite is a key-value server compatible with the redis wire protocol (resp), so the real redis-cli and client libraries can talk to it. it supports strings, lists, hashes, sets, key expiry, persistence with an append-only file, and pub/sub.

## the problem

databases feel like black boxes until you build one: protocol parsing, concurrency, expiry, durability, and what fsync actually costs.

## why build it

- works with redis-cli and existing client libraries out of the box
- covers network servers, data structures and durability
- benchmarkable against real redis with redis-benchmark

## how it works

```text
  redis-cli / client libs
           | resp over tcp
     [ connection handlers ]
           |
     [ command dispatcher ]
           |
     [ keyspace ] strings, lists, hashes, sets, ttl
       |                 |
  [ expiry: lazy + sampled ]   [ aof writer ] -> fsync policy
           |
     [ pub/sub hub ]
```

## features

- resp2 protocol parser and serializer
- get, set, del, incr, expire, ttl, keys
- lists, hashes, sets
- lazy and active key expiry
- append-only file persistence with configurable fsync
- pub/sub
- redis-benchmark compatible

## stack

`go` `resp protocol` `tcp` `epoll via netpoller`

## roadmap

- [ ] **m1, ping**: resp, tcp server
- [ ] **m2, strings**: get/set, expiry
- [ ] **m3, types**: lists, hashes, sets
- [ ] **m4, durable**: aof, replay
- [ ] **m5, pub/sub**: channels

## docs

| document | what's inside |
|:--|:--|
| [PRD.md](PRD.md) | goals, users, requirements, metrics, milestones, risks |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | components, data flow, design decisions |

---

<sub>by [v7xek](https://github.com/v7xek) · mit license</sub>
