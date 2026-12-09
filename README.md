# Task Runner

A concurrent, fault-tolerant task runner written in Go. Built incrementally to explore idiomatic Go and production-grade system design.

## Features

- **HTTP API** — submit, query, and manage tasks over REST
- **CLI** — interact with the runner from the terminal
- **Worker pool** — bounded concurrency for task execution
- **Persistent storage** — tasks survive restarts
- **Fault tolerance** — retries, graceful shutdown, and recovery of in-flight work
