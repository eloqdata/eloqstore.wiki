# EloqStore FAQ

## How does EloqStore avoid recursively updating parent nodes when writing B+ tree pages?
Each B+ tree pointer stores a logical page ID rather than a raw physical address. A manifest tracks the mapping from logical IDs to physical pages:

- When a child node is updated, EloqStore writes a new physical page and updates the manifest entry for that logical ID.
- Parent nodes keep pointing at the same logical IDs, so they require no modifications.

This approach eliminates the classic “bubble up” cost of rewriting parent pages, and it isolates writers from readers even under concurrent workloads.

## How should I use `ExecSync` / `ExecAsyn` with coroutines?
EloqStore coroutines are transparent to callers. There are two integration patterns:

1. **Default (standalone) mode**: EloqStore spins up its own shard threads, and all coroutines run on those threads. You simply call `ExecSync`/`ExecAsyn` from ordinary application threads; no coroutine framework is required in your code.
2. **Embedded module mode (`ELOQ_MODULE_ENABLED`)**: EloqStore reuses the thread pool from our fork of brpc (<https://github.com/eloqdata/brpc>). In this mode you must periodically call `EloqStore::WorkOneRound()` to drive the engine’s coroutine loop. EloqKV adopts this embedding model so that scheduling across RPC & storage stays coordinated.

In both cases the `ExecSync`/`ExecAsyn` APIs remain the same; the difference lies in who owns the event loop and threads.
