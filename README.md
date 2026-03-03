# Connection Pool

A lightweight connection pool for managing reusable connections in Node.js services.

## Install

```bash
npm install
```

## API

### initialize(cfg: PoolConfig): void
Initializes the pool with configuration; resets state and pre‑allocates minConnections.

### acquire(): Connection | null
Acquire an idle connection or create a new one if under maxConnections. Returns null if pool is exhausted.

### release(connectionId: string): void
Return a previously acquired connection to the pool.

### getStats(): PoolStats
Returns current pool statistics (total, idle, active, waiting).

### destroyPool(): void
Destroy all connections and clear internal state.

## Types

#### PoolConfig
- `minConnections`: number — minimum number of connections to maintain.
- `maxConnections`: number — maximum allowed connections.
- `idleTimeoutMs`: number — how long a connection may stay idle before being removed.
- `acquireTimeoutMs`: number — time to wait for a connection before giving up.

#### PoolStats
- `total`: number — total connections created.
- `idle`: number — number currently idle.
- `active`: number — number currently in use.
- `waiting`: number — how many callers have tried to acquire while pool was exhausted.

## Usage Example

```ts
import { initialize, acquire, release, getStats, destroyPool, PoolConfig } from "./connectionPool";

initialize({ minConnections: 2, maxConnections: 5, idleTimeoutMs: 30000, acquireTimeoutMs: 5000 });

const conn = acquire();
if (conn) {
  // use the connection
  console.log("got connection", conn.id);
  release(conn.id);
}

console.log(getStats());

destroyPool();
```

The example above calls functions defined in `connectionPool.ts` to illustrate typical usage.

## Source

Implementation lives in `connectionPool.ts`.

