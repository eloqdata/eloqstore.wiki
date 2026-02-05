# Rust SDK Quick Start

This guide will help you quickly get started with the EloqStore Rust SDK, including environment setup, dependency addition, and running example applications.

## Build Environment Options

You have two build environment options:

1. **Local environment**: Install dependencies yourself on Ubuntu 24.04
2. **Pre-configured CI Docker image** (recommended): Dependencies are pre-installed for quick start

After the environment is ready, you will:

- Add the SDK to your project via **Cargo git dependency**
- Run a minimal example application

---

## Option A: Local Environment (Ubuntu 24.04)

The repository provides an installation script:

- `scripts/install_dependency_ubuntu2404.sh`

This script installs system packages (cmake/ninja, compilers, headers, etc.) and builds/installs several third-party dependencies (e.g., glog, liburing, AWS SDK, etc.) into the system.

Run from the repository root:

```bash
bash scripts/install_dependency_ubuntu2404.sh
```

**Notes:**

- The script uses `sudo` and installs dependencies into system directories (e.g., `/usr/include`, `/usr/lib`)
- It may take a while (download + build)

## Option B: Use CI Docker Image (Recommended, Quick Start)

We provide a pre-configured Ubuntu 24.04 build image with dependencies already installed:

- Docker Hub: [`eloqdata/eloq-dev-ci-ubuntu2404`](https://hub.docker.com/r/eloqdata/eloq-dev-ci-ubuntu2404)

Example usage:

```bash
docker pull eloqdata/eloq-dev-ci-ubuntu2404:latest

# Run from your workspace/repository root
docker run -it --security-opt seccomp=unconfined eloqdata/eloq-dev-ci-ubuntu2404:latest /bin/bash
```

Inside the container, you can build your application with `cargo` as usual.

---

## Prerequisites

- Rust 1.70 or higher
- Linux kernel 6.8+ (with io_uring support)
- CMake 3.16 or higher
- C++ compiler with C++17 support
- Python 3 (for build scripts)

---

## Add EloqStore to Your Cargo Project (Git Dependency)

Create a new Rust application:

```bash
cargo new my-eloqstore-app
cd my-eloqstore-app
```

Edit `Cargo.toml` and add the dependency:

```toml
[package]
name = "my-eloqstore-app"
version = "0.1.0"
edition = "2021"

[dependencies]
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git" }
```

**Version Pinning (Recommended for Production):**

If you need to pin a specific version for reproducibility, you can use the `rev` parameter:

```toml
[dependencies]
# Use the latest main branch (default)
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git" }

# Pin to a specific commit (recommended for production)
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", rev = "<COMMIT_SHA>" }

# Use a specific branch
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", branch = "main" }

# Use a specific tag
eloqstore = { git = "https://github.com/eloqdata/eloqstore.git", tag = "v1.0.0" }
```

**Note:**
- When `rev` is not specified, the latest commit from the repository will be used (suitable for development)
- Production environments should use `rev` to pin versions for build consistency

---

## Run a Minimal Example

Replace `src/main.rs` with the following:

```rust
use eloqstore::{EloqStore, Options, TableIdentifier};
use std::time::{SystemTime, UNIX_EPOCH};

fn timestamp_ms() -> u64 {
    SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64
}

fn main() -> Result<(), eloqstore::KvError> {
    // 1) Configure
    let mut opts = Options::new()?;
    opts.set_num_threads(1)?;
    opts.add_store_path("/tmp/eloqstore_demo")?;

    // 2) Start store
    let mut store = EloqStore::new(&opts)?;
    store.start()?;

    // 3) Use a table
    let table = TableIdentifier::new("demo_table", 0)?;
    let ts = timestamp_ms();

    // 4) Put/Get operations
    store.put(&table, b"hello", b"world", ts)?;
    let v = store.get(&table, b"hello")?.expect("value not found");
    println!("GET hello -> {}", String::from_utf8_lossy(&v));

    // 5) Stop
    store.stop();
    Ok(())
}
```

Build and run:

```bash
cargo build 

cargo run
```

If everything works correctly, you should see the output:

```
GET hello -> world
```

---

## Building Static Executables (Optional)

To build self-contained executables that don't require `libeloqstore_combine.so` at runtime, use static linking:

```bash
# Build a static executable
export ELOQSTORE_STATIC_EXE=1
cargo build --release 

# Run it anywhere in the container - no libeloqstore_combine file needed!
./target/release/{your_bin_path}
```

**Note**: Static executables still require some system dynamic libraries (libc, libpthread, libzstd, etc.), but these are standard libraries widely used in modern Linux development and are already configured in our [CI Docker image](https://hub.docker.com/r/eloqdata/eloq-dev-ci-ubuntu2404).

**When to use static linking:**
- Single-process deployments
- Quick and stable deployment
- When you want a self-contained executable

**When to use dynamic linking:**
- Multiple processes on the same device (saves memory)
- Smaller executable size is important
---

## More Examples

Check out examples in the `eloqstore/examples/` directory:

- `basic_usage.rs` - Basic operations example (put/get/delete/scan/floor)
- `cloud_storage.rs` - Cloud storage configuration example

Run examples:

```bash
cargo run --example basic_usage
cargo run --example cloud_storage
```

---

## Next Steps

- Check out the [Usage Guide](SDK/Rust/Usage-Guide) for detailed API documentation and two API styles
- Read the [API Usage Guide](API%20Usage%20Guide) to understand the underlying C++ API design
- View the [Overview](Overview) to understand the architecture design

---

## Common Issues

### Error: "Failed to start EloqStore"

**Possible causes:**
- Storage path doesn't exist or lacks write permissions
- System doesn't meet prerequisites (kernel version, io_uring support)
- Dependency libraries not properly installed

**Solutions:**
- Ensure the storage path exists: `mkdir -p /tmp/eloqstore_demo`
- Check kernel version: `uname -r` (requires 6.8+)
- Check io_uring support: `ls /sys/fs/io_uring`
- If using a local environment, ensure the installation script has been run

### Error: "Key not found"

**Possible causes:**
- Incorrect key name
- Data not successfully written
- Table identifier (TableIdentifier) mismatch

**Solutions:**
- Check key name spelling
- Confirm write operation succeeded (check return value)
- Ensure using the same table name and partition ID

### Error: Compilation or linking errors

**Possible causes:**
- Dependencies not properly installed
- Incompatible C++ compiler version
- CMake version too low

**Solutions:**
- Use Docker image (recommended)
- Or run `scripts/install_dependency_ubuntu2404.sh`
- Check compiler version: `g++ --version` (requires C++17 support)

### Build time is very long

**Note:**
- Initial build requires compiling approximately 31MB of C++ source code (Abseil, Boost, AWS SDK, etc.)
- This is normal, subsequent builds will be faster (incremental compilation)

---

## More Resources

- [Usage Guide](SDK/Rust/Usage-Guide) - Detailed API usage guide
- [API Usage Guide](API%20Usage%20Guide) - Underlying C++ API documentation
- [EloqStore FAQ](EloqStore-FAQ) - Frequently asked questions
- [Overview](Overview) - Architecture design overview
