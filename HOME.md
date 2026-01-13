# Welcome to EloqStore

EloqStore is a persistent key/value storage engine where keys and values are arbitrary byte streams. It is implemented as a C++ library developed by EloqData. It focuses on delivering predictable, low-latency access for cache-miss reads while efficiently utilizing high-speed storage hardware such as NVMe SSDs.

EloqStore leverages coroutine-based execution and asynchronous I/O (e.g., io_uring) to maximize parallelism and minimize blocking, allowing it to fully exploit the I/O capabilities of modern devices. It integrates with object storage systems (such as AWS S3 or Google Cloud Storage) to persist data beyond local storage without impeding foreground performance.

EloqStore was originally developed to serve as the storage engine under the Data Substrate architecture, focusing on low-latency reads and high-throughput batch writes. It can also be used independently as the storage layer in other systems.
