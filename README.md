# Connection Pool

A lightweight connection pool for managing reusable connections in Node.js services.

Source: `connectionPool.ts`

## Install

```bash
npm install
```

## API Reference

### Interfaces

#### `PoolConfig`

Configuration object passed to `initialize`. All fields are required.

| Property | Type | Description |
|---|---|---|
| `minConnections` | `number` | Minimum number of connections to pre-create on initialization. |
| `maxConnections` | `number` | Maximum number of connections the pool will hold. |
| `idleTimeoutMs` | `number` | How long (ms) an idle connection can remain before being eligible for cleanup. |
| `acquireTimeoutMs` | `number` | Maximum time (ms) to wait when acquiring a connection. |

#### `PoolStats`

Snapshot of current pool statistics returned by `getStats`.

| Property | Type | Description |
|---|---|---|
| `total` | `number` | Total number of connections in the pool. |
| `idle` | `number` | Number of connections not currently in use. |
| `active` | `number` | Number of connections currently acquired. |
| `waiting` | `number` | Number of callers waiting for a connection. |

### Functions

#### `initialize(cfg: PoolConfig): void`

Initialize the pool with the given configuration. Resets any existing pool state and pre-creates `minConnections` connections.

#### `acquire(): Connection | null`

Acquire an available connection from the pool. If an idle connection exists it is returned immediately. If the pool has not reached `maxConnections`, a new connection is created. Returns `null` when the pool is exhausted.

#### `release(connectionId: string): void`

Release a previously acquired connection back to the pool by its ID, making it available for reuse.

#### `getStats(): PoolStats`

Return a snapshot of current pool statistics including total, idle, active, and waiting counts.

#### `destroyPool(): void`

Destroy the pool and reset all internal state. All connections are removed and counters are zeroed.

## Usage Example

```typescript
import { initialize, acquire, release, getStats, destroyPool } from "./connectionPool";

// Initialize the pool
initialize({
  minConnections: 2,
  maxConnections: 10,
  idleTimeoutMs: 30000,
  acquireTimeoutMs: 5000,
});

// Acquire a connection
const conn = acquire();
if (conn) {
  console.log("Using connection", conn.id);
  // ... do work ...

  // Release it back
  release(conn.id);
}

// Check pool stats
console.log(getStats());

// Tear down when done
destroyPool();
```
