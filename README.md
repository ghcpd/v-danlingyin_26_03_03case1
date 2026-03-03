# Connection Pool

A lightweight connection pool for managing reusable connections in Node.js services.

## Install

```bash
npm install
```

## API Reference

Source file: [`connectionPool.ts`](connectionPool.ts)

### Interfaces

#### PoolConfig

Configuration object for initializing the connection pool.

```typescript
interface PoolConfig {
  minConnections: number;      // Minimum number of connections to maintain in the pool
  maxConnections: number;      // Maximum number of connections the pool can create
  idleTimeoutMs: number;       // Time in milliseconds before idle connections are removed
  acquireTimeoutMs: number;    // Time in milliseconds to wait when acquiring a connection
}
```

**Properties:**
- `minConnections`: The pool will pre-create this many connections on initialization. Recommended: 2–5 depending on your workload.
- `maxConnections`: Hard limit on the total number of connections. Once reached, further acquire requests will wait or fail.
- `idleTimeoutMs`: Connections unused for this duration may be cleaned up.
- `acquireTimeoutMs`: Timeout for acquiring a connection from the pool.

#### PoolStats

Statistics snapshot of the current pool state.

```typescript
interface PoolStats {
  total: number;    // Total connections in the pool
  idle: number;     // Number of idle (unused) connections
  active: number;   // Number of active (in-use) connections
  waiting: number;  // Number of requests waiting for a connection
}
```

### Functions

#### `initialize(cfg: PoolConfig): void`

Initialize the pool with the given configuration. Must be called once before using `acquire()`.

**Parameters:**
- `cfg` (PoolConfig): Configuration object specifying pool size and timeouts.

**Example:**
```typescript
import { initialize, acquire, release, getStats } from './connectionPool';

initialize({
  minConnections: 2,
  maxConnections: 10,
  idleTimeoutMs: 30000,
  acquireTimeoutMs: 5000,
});
```

#### `acquire(): Connection | null`

Attempt to acquire an available connection from the pool. Returns `null` if the pool is exhausted and no new connections can be created.

**Returns:**
- A `Connection` object if successful, or `null` if the pool is at max capacity.

**Example:**
```typescript
const conn = acquire();
if (conn) {
  console.log(`Got connection: ${conn.id}`);
  // Use the connection...
  release(conn.id);
} else {
  console.log('Pool exhausted; request is queued.');
}
```

#### `release(connectionId: string): void`

Release a previously acquired connection back to the pool, making it available for reuse. Call this after you finish using a connection.

**Parameters:**
- `connectionId` (string): The ID of the connection to release.

**Example:**
```typescript
const conn = acquire();
if (conn) {
  // Do work with conn...
  release(conn.id);  // Return to pool
}
```

#### `getStats(): PoolStats`

Return a snapshot of the current pool statistics.

**Returns:**
- A `PoolStats` object containing total, idle, active, and waiting counts.

**Example:**
```typescript
const stats = getStats();
console.log(`Pool stats: ${stats.total} total, ${stats.active} active, ${stats.idle} idle, ${stats.waiting} waiting`);
```

#### `destroyPool(): void`

Destroy the pool and reset all internal state. Useful for cleanup and testing.

**Example:**
```typescript
// After tests or shutdown
destroyPool();
```

## Usage Example

```typescript
import { initialize, acquire, release, getStats, destroyPool } from './connectionPool';

// Initialize pool
initialize({
  minConnections: 2,
  maxConnections: 10,
  idleTimeoutMs: 30000,
  acquireTimeoutMs: 5000,
});

// Acquire and use a connection
const conn = acquire();
if (conn) {
  console.log(`Using connection ${conn.id}`);
  // Do some work...
  release(conn.id);
}

// Check pool health
const stats = getStats();
console.log(`Pool: ${stats.total} total, ${stats.active} in use, ${stats.idle} idle`);

// Cleanup (e.g., on shutdown)
destroyPool();
```

## Notes

- Always call `release()` after using a connection to return it to the pool.
- Monitor `getStats()` to detect pool contention or hot spots.
- Use `destroyPool()` for cleanup during testing or application shutdown.
