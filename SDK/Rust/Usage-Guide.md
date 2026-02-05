# Rust SDK Usage Guide

This document describes how to use the EloqStore Rust SDK. The EloqStore Rust SDK provides two API styles, and you can choose the appropriate one based on your use case.

## Installation

Add the dependency in `Cargo.toml` (using git import):

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2021"

[dependencies]
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git" }
```

**Version Pinning (Recommended for Production):**

If you need to pin a specific version for reproducibility, you can use the `rev` parameter:

```toml
[dependencies]
# Use the latest main branch (default, suitable for development)
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git" }

# Pin to a specific commit (recommended for production)
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", rev = "<COMMIT_SHA>" }

# Use a specific branch
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", branch = "main" }

# Use a specific tag
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", tag = "v1.0.0" }
```

For more installation instructions, refer to the [Quick Start](SDK/Rust/Quick-Start) guide.

## Initialize EloqStore

Regardless of which style you use, you need to initialize and start EloqStore first:

```rust
use eloqstore::{EloqStore, Options, TableIdentifier};

// Configure options
let mut opts = Options::new()?;
opts.set_num_threads(1)?;
opts.add_store_path("/tmp/eloq_store")?;

// Create and start the store instance
let mut store = EloqStore::new(&opts)?;
store.start()?;

// Define table identifier
let table = TableIdentifier::new("demo", 0)?;
```

## API Styles

The EloqStore Rust SDK provides two API styles:

1. **RocksDB-style API (Concise Style)**: Provides a concise interface similar to RocksDB, suitable for rapid development
2. **Request Trait API (Request Style)**: Type-safe API based on traits, providing finer-grained control and more information

---

## Style One: RocksDB-style API (Concise Style)

The concise style provides direct method calls, simple to use, suitable for most common scenarios.

### Write Operations

#### Single Write

```rust
use std::time::{SystemTime, UNIX_EPOCH};

fn timestamp_ms() -> u64 {
    SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64
}

// Put operation
let ts = timestamp_ms();
store.put(&table, b"key1", b"value1", ts)?;
```

#### Batch Write

```rust
let keys: Vec<&[u8]> = vec![b"key1", b"key2", b"key3"];
let values: Vec<&[u8]> = vec![b"value1", b"value2", b"value3"];
let ts = timestamp_ms();

store.put_batch(&table, &keys, &values, ts)?;
```

**Function Signatures:**
- `put(&self, tbl: &TableIdentifier, key: &[u8], value: &[u8], ts: u64) -> Result<(), KvError>`
- `put_batch(&self, tbl: &TableIdentifier, keys: &[&[u8]], values: &[&[u8]], ts: u64) -> Result<(), KvError>`

**⚠️ Batch Write Requirements:**
- All key-value pairs use the **same timestamp** (`ts` parameter)
- All keys must be **sorted in ascending order**
- All keys must be **unique** (no duplicates)
- `keys` and `values` arrays must have the same length

### Read Operations

#### Single Read

```rust
// Get operation
match store.get(&table, b"key1")? {
    Some(value) => {
        println!("Found: {:?}", value);
    }
    None => {
        println!("Key not found");
    }
}
```

**Function Signature:**
- `get(&self, tbl: &TableIdentifier, key: &[u8]) -> Result<Option<Vec<u8>>, KvError>`

**Return Values:**
- `Ok(Some(value))` - Key-value pair found
- `Ok(None)` - Key does not exist
- `Err(e)` - An error occurred

### Delete Operations

#### Single Delete

```rust
let ts = timestamp_ms();
store.delete(&table, b"key1", ts)?;
```

#### Batch Delete

```rust
let keys: Vec<&[u8]> = vec![b"key1", b"key2", b"key3"];
let ts = timestamp_ms();

store.delete_batch(&table, &keys, ts)?;
```

**Function Signatures:**
- `delete(&self, tbl: &TableIdentifier, key: &[u8], ts: u64) -> Result<(), KvError>`
- `delete_batch(&self, tbl: &TableIdentifier, keys: &[&[u8]], ts: u64) -> Result<(), KvError>`

**⚠️ Batch Delete Requirements:**
- All delete operations use the **same timestamp** (`ts` parameter)
- All keys must be **sorted in ascending order**
- All keys must be **unique** (no duplicates)

### Scan Operations

```rust
// Scan all key-value pairs in the specified range
let entries = store.scan(&table, b"key1", b"key5")?;

for entry in entries {
    println!("Key: {:?}, Value: {:?}", entry.key, entry.value);
}
```

**Function Signature:**
- `scan(&self, tbl: &TableIdentifier, begin: &[u8], end: &[u8]) -> Result<Vec<KvEntry>, KvError>`

**Return Values:**
- `KvEntry` contains `key`, `value`, `timestamp`, `expire_ts`

### Floor Operations

Floor operation finds the greatest key that is less than or equal to the given key:

```rust
match store.floor(&table, b"key3")? {
    Some((key, value)) => {
        println!("Floor key: {:?}, value: {:?}", key, value);
    }
    None => {
        println!("No floor key found");
    }
}
```

**Function Signature:**
- `floor(&self, tbl: &TableIdentifier, key: &[u8]) -> Result<Option<(Vec<u8>, Vec<u8>)>, KvError>`

**Return Values:**
- `Ok(Some((key, value)))` - Floor key-value pair found
- `Ok(None)` - Not found (all keys are greater than the given key)
- `Err(e)` - An error occurred

---

## Style Two: Request Trait API (Request Style)

The request style provides a more flexible and type-safe API, allowing access to more metadata (such as timestamps and expiration times), and supports chained calls and finer-grained control.

### Write Operations

#### Using WriteRequest

```rust
use eloqstore::{WriteRequest};

let ts = timestamp_ms();

// Single write
let req = WriteRequest::new(table.clone())
    .put(b"key1", b"value1", ts);
store.exec_sync(req)?;

// Chained calls for multiple operations (batch write)
// ⚠️ Important: Batch operations must use the same timestamp
let ts_batch = timestamp_ms();
let req = WriteRequest::new(table.clone())
    .put(b"key1", b"value1", ts_batch)  // Use same timestamp
    .put(b"key2", b"value2", ts_batch)  // Use same timestamp
    .delete(b"key3", ts_batch);        // Use same timestamp
store.exec_sync(req)?;
```

**WriteRequest Methods:**
- `new(table: TableIdentifier) -> Self` - Create a new write request
- `put(mut self, key: &[u8], value: &[u8], timestamp: u64) -> Self` - Add put operation (chainable)
- `delete(mut self, key: &[u8], timestamp: u64) -> Self` - Add delete operation (chainable)
- `is_empty(&self) -> bool` - Check if request is empty

**⚠️ Batch Write Requirements:**
- All operations must use the **same timestamp**
- All keys must be **sorted in ascending order**
- All keys must be **unique** (no duplicates)

**Execution:**
- `store.exec_sync(req) -> Result<WriteResponse, KvError>`

**WriteResponse:**
```rust
pub struct WriteResponse {
    pub success: bool,
}
```

### Read Operations

#### Using ReadRequest

```rust
use eloqstore::{ReadRequest, ReadResponse};

let req = ReadRequest::new(table.clone(), b"key1");
let resp: ReadResponse = store.exec_sync(req)?;

println!("Value: {:?}", resp.value);
println!("Timestamp: {}", resp.timestamp);
println!("Expire timestamp: {}", resp.expire_ts);
```

**ReadRequest Methods:**
- `new(table: TableIdentifier, key: &[u8]) -> Self` - Create a read request

**ReadResponse:**
```rust
pub struct ReadResponse {
    pub value: Vec<u8>,      // Value
    pub timestamp: u64,       // Write timestamp
    pub expire_ts: u64,      // Expiration timestamp (0 means never expires)
}
```

**Error Handling:**
- If the key doesn't exist, `exec_sync` will return `Err(KvError::NotFound)`

### Scan Operations

#### Using ScanRequest

```rust
use eloqstore::{ScanRequest, ScanResponse};

// Basic scan
let req = ScanRequest::new(table.clone())
    .range(b"key1", b"key5", true);  // true means begin is inclusive
let resp: ScanResponse = store.exec_sync(req)?;

for entry in resp.entries {
    println!("Key: {:?}, Value: {:?}, TS: {}", 
        entry.key, entry.value, entry.timestamp);
}

// Scan with pagination
let req = ScanRequest::new(table.clone())
    .range(b"key1", b"key100", true)
    .pagination(100, 1024 * 1024);  // Max 100 entries or 1MB
let resp: ScanResponse = store.exec_sync(req)?;

// Check if there's more data
if resp.has_more {
    // Continue scanning next batch
}
```

**ScanRequest Methods:**
- `new(table: TableIdentifier) -> Self` - Create a scan request
- `range(mut self, begin: &[u8], end: &[u8], inclusive: bool) -> Self` - Set scan range
  - `begin` - Start key
  - `end` - End key (exclusive)
  - `inclusive` - Whether `begin` is inclusive
- `pagination(mut self, max_entries: usize, max_size: usize) -> Self` - Set pagination parameters
  - `max_entries` - Maximum number of entries
  - `max_size` - Maximum bytes

**ScanResponse:**
```rust
pub struct ScanResponse {
    pub entries: Vec<KvEntry>,  // Scan results
    pub has_more: bool,         // Whether there's more data
}

pub struct KvEntry {
    pub key: Vec<u8>,
    pub value: Vec<u8>,
    pub timestamp: u64,
    pub expire_ts: u64,
}
```

### Floor Operations

#### Using FloorRequest

```rust
use eloqstore::{FloorRequest, FloorResponse};

let req = FloorRequest::new(table.clone(), b"key3");
match store.exec_sync(req) {
    Ok(resp: FloorResponse) => {
        println!("Floor key: {:?}", resp.key);
        println!("Floor value: {:?}", resp.value);
        println!("Timestamp: {}", resp.timestamp);
        println!("Expire timestamp: {}", resp.expire_ts);
    }
    Err(KvError::NotFound) => {
        println!("No floor key found");
    }
    Err(e) => {
        eprintln!("Error: {:?}", e);
    }
}
```

**FloorRequest Methods:**
- `new(table: TableIdentifier, key: &[u8]) -> Self` - Create a floor request

**FloorResponse:**
```rust
pub struct FloorResponse {
    pub key: Vec<u8>,        // Floor key
    pub value: Vec<u8>,      // Floor value
    pub timestamp: u64,      // Write timestamp
    pub expire_ts: u64,      // Expiration timestamp
}
```

---

## Comparison of the Two Styles

| Feature | RocksDB-style API | Request Trait API |
|------|------------------|-------------------|
| **Ease of Use** | ⭐⭐⭐⭐⭐ Very concise | ⭐⭐⭐⭐ Requires more code |
| **Type Safety** | ⭐⭐⭐⭐ Good | ⭐⭐⭐⭐⭐ Fully type-safe |
| **Metadata Access** | ⭐⭐ Limited (scan and floor return partial metadata) | ⭐⭐⭐⭐⭐ Full access to timestamps and expiration times |
| **Chained Calls** | ❌ Not supported | ✅ Supported (WriteRequest, ScanRequest) |
| **Flexibility** | ⭐⭐⭐ Suitable for common scenarios | ⭐⭐⭐⭐⭐ Supports advanced configuration |
| **Performance** | ⭐⭐⭐⭐⭐ Same | ⭐⭐⭐⭐⭐ Same |

### Selection Recommendations

**Use RocksDB-style API when:**
- Need rapid prototype development
- Don't need access to timestamps and expiration times
- Code conciseness is a priority

**Use Request Trait API when:**
- Need access to complete metadata (timestamps, expiration times)
- Need to build complex requests with chaining
- Need finer-grained control (e.g., scan pagination)
- Need type-safe API

---

## Error Handling

Both styles use the same error types:

```rust
use eloqstore::KvError;

match store.get(&table, b"key") {
    Ok(Some(value)) => println!("Found: {:?}", value),
    Ok(None) => println!("Key not found"),
    Err(KvError::NotFound) => println!("Key not found"),
    Err(KvError::InvalidArgs) => println!("Invalid arguments"),
    Err(KvError::OutOfMem) => println!("Out of memory"),
    Err(KvError::IoFail) => println!("IO error"),
    Err(e) => println!("Other error: {:?}", e),
}
```

**Common Error Types:**
- `KvError::NotFound` - Key does not exist
- `KvError::InvalidArgs` - Invalid arguments
- `KvError::OutOfMem` - Out of memory
- `KvError::IoFail` - IO error
- `KvError::NotRunning` - Store not started
- `KvError::Corrupted` - Data corruption

---

## Configuration Options

```rust
let mut opts = Options::new()?;

// Set thread count
opts.set_num_threads(4)?;

// Set buffer pool size (in bytes)
opts.set_buffer_pool_size(1024 * 1024 * 256);  // 256MB

// Set data page size (in bytes)
opts.set_data_page_size(4096)?;

// Add store path
opts.add_store_path("/path/to/data")?;

// Enable append mode
opts.set_data_append_mode(true);

// Enable compression
opts.set_enable_compression(true);

// Configure cloud storage (optional)
opts.set_cloud_store_path("s3://bucket/path")?;
opts.set_cloud_provider("aws")?;
opts.set_cloud_region("us-east-1")?;
opts.set_cloud_credentials("access_key", "secret_key")?;
opts.set_cloud_verify_ssl(true);

// Validate configuration
assert!(opts.validate());
```

---

## Cleanup Resources

```rust
// Stop the store
store.stop();

// Check if stopped
if store.is_stopped() {
    println!("Store is stopped");
}
```

---

## Complete Examples

### Using RocksDB-style API

```rust
use eloqstore::{EloqStore, Options, TableIdentifier};
use std::time::{SystemTime, UNIX_EPOCH};

fn main() -> Result<(), eloqstore::KvError> {
    let mut opts = Options::new()?;
    opts.set_num_threads(1)?;
    opts.add_store_path("/tmp/eloq_store")?;
    
    let mut store = EloqStore::new(&opts)?;
    store.start()?;
    
    let table = TableIdentifier::new("demo", 0)?;
    let ts = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64;
    
    // Write
    store.put(&table, b"key1", b"value1", ts)?;
    
    // Read
    if let Some(value) = store.get(&table, b"key1")? {
        println!("Got: {:?}", value);
    }
    
    // Scan
    let entries = store.scan(&table, b"key1", b"key5")?;
    for entry in entries {
        println!("{:?} => {:?}", entry.key, entry.value);
    }
    
    store.stop();
    Ok(())
}
```

### Using Request Trait API

```rust
use eloqstore::{EloqStore, Options, TableIdentifier, ReadRequest, WriteRequest, ScanRequest};
use std::time::{SystemTime, UNIX_EPOCH};

fn main() -> Result<(), eloqstore::KvError> {
    let mut opts = Options::new()?;
    opts.set_num_threads(1)?;
    opts.add_store_path("/tmp/eloq_store")?;
    
    let mut store = EloqStore::new(&opts)?;
    store.start()?;
    
    let table = TableIdentifier::new("demo", 0)?;
    let ts = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64;
    
    // Write (chained calls)
    // ⚠️ Note: Batch operations must use the same timestamp
    let write_req = WriteRequest::new(table.clone())
        .put(b"key1", b"value1", ts)  // Use same timestamp
        .put(b"key2", b"value2", ts);  // Use same timestamp
    store.exec_sync(write_req)?;
    
    // Read (get complete metadata)
    let read_req = ReadRequest::new(table.clone(), b"key1");
    let read_resp = store.exec_sync(read_req)?;
    println!("Value: {:?}, TS: {}", read_resp.value, read_resp.timestamp);
    
    // Scan (with pagination)
    let scan_req = ScanRequest::new(table.clone())
        .range(b"key1", b"key5", true)
        .pagination(100, 1024 * 1024);
    let scan_resp = store.exec_sync(scan_req)?;
    for entry in scan_resp.entries {
        println!("{:?} => {:?} (ts: {})", 
            entry.key, entry.value, entry.timestamp);
    }
    
    store.stop();
    Ok(())
}
```

---

## More Resources

- [Quick Start](SDK/Rust/Quick-Start) - Quick start guide
- [API Usage Guide](API%20Usage%20Guide) - Underlying C++ API documentation
- [Overview](Overview) - Architecture design overview
