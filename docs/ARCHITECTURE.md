# redis-lite: architecture

## overview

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

## components

| component | responsibility |
|:--|:--|
| **server** | accept and manage connections |
| **protocol** | resp parsing |
| **store** | typed keyspace |
| **expiry** | ttl handling |
| **aof** | persistence |

## data flow

1. client sends resp array
2. dispatcher looks up command
3. store executes
4. write commands append to aof
5. reply serialized back

## design decisions

### go for the server

- **why:** goroutines and netpoller keep the code simple
- **considered:** c with epoll
