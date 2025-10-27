# rusty-lsm

Learning LevelDB by re-implementing its core LSM tree ideas in Rust.

This project is an educational, minimal key-value store inspired by LevelDB.  
The goal is not to be production-ready. The goal is to make the core storage pipeline
(WAL → memtable → SSTables → compaction) small, readable, and hackable.

Concretely:
- Writes go to a write-ahead log (durability) and an in-memory ordered table (fast reads).
- When the in-memory table grows too large, it will be flushed to an immutable,
  sorted on-disk table ("SSTable").
- Over time, multiple SSTables get merged ("compaction") to keep lookups efficient
  and discard stale versions of keys.

This is the same general pattern that LevelDB pioneered and modern KV engines like
Pebble build on. It's also the style of storage engine that execution-layer Ethereum
clients rely on to persist state.

---

## Status

**Phase 1 (implemented in this repo right now):**
- `DB::open(path)` creates/opens a database directory.
- A write-ahead log (`wal.log`) is maintained in that directory.
- Every `put(key, value)`:
  1. appends a record to the WAL (so the write survives crashes),
  2. updates an in-memory ordered `BTreeMap` (the "memtable").
- On startup, the DB replays `wal.log` to rebuild the memtable, so data
  is still available after restart.
- `get(key)` reads from the memtable.

We have an end-to-end test:
1. open DB
2. write keys
3. drop DB (simulate process exit)
4. reopen DB
5. previously written keys are still there (recovered by WAL replay)

This already demonstrates:
- durability model (WAL first, then memory view),
- crash recovery semantics,
- a clean separation between "persistent log" and "queryable state".

**Phase 2 (planned next):**
- Add an SSTable layer:
  - When the memtable exceeds some size threshold, we freeze it and write its
    contents (already sorted by key) to a new immutable file on disk,
    e.g. `sst-000001.sst`.
  - After flushing, we clear the memtable (start a fresh one).
- Reads become:
  1. check the live memtable,
  2. search newest → oldest SSTables on disk.
- Startup now also loads metadata for all existing SSTables so they are part of reads.

This is where the design truly becomes an LSM tree:
WAL → memtable → immutable sorted runs on disk.

**Phase 3 (planned):**
- Manual compaction:
  - Merge multiple SSTables into one bigger sorted SSTable.
  - Drop stale versions of the same key (keep only the most recent).
  - Delete the old smaller SSTables.
- This reduces read amplification and cleanup old history.

**Phase 4 (stretch goals / nice-to-have):**
- Sparse block index inside each SSTable so we don't have to linear-scan a whole file.
- Simple Bloom filters to quickly skip SSTables that definitely don't contain a key.
- Basic "delete" (tombstones) semantics.
- fsync tuning / durability knobs.
- Very lightweight metrics / debug dump for observability.

None of these are required to understand the main storage pipeline, but they mirror what real engines do for performance.

---

## Architecture

At a high level, the engine is built out of four main pieces:

### 1. WAL (Write-Ahead Log)
File: `wal.rs`

- Append-only log file: `wal.log`.
- For every `put(key, value)`, we encode:
  - key length (u32 LE)
  - value length (u32 LE)
  - key bytes
  - value bytes
- The write hits disk in order. This gives durability even if we crash.
- On startup, we replay the WAL from the beginning and rebuild the in-memory view.

Why:
- This guarantees "at least once" persistence of writes.
- It's the same first step LevelDB takes before touching in-memory state.

### 2. Memtable
File: `memtable.rs`

- An in-memory ordered map (currently a `BTreeMap<Vec<u8>, Vec<u8>>`).
- Represents the latest view of all keys.
- Fast to query (`get`), fast to update in memory.
- After WAL replay, the memtable becomes the current state.

Why:
- LevelDB keeps recent writes in a skiplist-based memtable.
- We use `BTreeMap` for simplicity and determinism.
- The memtable is what you actually read from during `get`.

### 3. SSTable (planned in Phase 2)
File: `sstable.rs` (will be added)

- When the memtable grows large, we "freeze" it and dump it as one sorted,
  immutable file on disk (an SSTable).
- Each SSTable is just: key/value pairs sorted by key, laid out sequentially.
- After flushing, the live memtable is cleared and starts fresh.
- Reads need to check:
  - first the current memtable,
  - then each SSTable (newest first, since newer tables shadow older tables).

Why:
- This turns lots of random updates into a few big sequential writes.
- SSTables are immutable, so they are easy to merge later.
- This is the main LSM trick: writes are append/flush, not random in-place updates.

### 4. Compaction (planned in Phase 3)
File: `compact.rs` (will be added)

- Over time you get many SSTables on disk.
- Compaction merges them:
  - take N SSTables,
  - merge-sort them by key,
  - keep only the newest value per key,
  - write a single new SSTable,
  - delete the old ones.
- This keeps lookups efficient and storage bounded.

Why:
- Without compaction, reads get slower (you'd have to scan tons of SSTables).
- Compaction is the heart of making an LSM tree practical long-term.

---

## Code layout

Planned directory structure:

```text
rusty-lsm/
  Cargo.toml
  README.md
  src/
    lib.rs        // public API surface (re-exports DB)
    db.rs         // DB struct: open, put, get, future flush hooks
    wal.rs        // WAL: append + replay
    memtable.rs   // in-memory ordered state
    sstable.rs    // (Phase 2) immutable on-disk tables
    compact.rs    // (Phase 3) SSTable merge/cleanup
  tests/
    persistence.rs // crash/restart durability test

