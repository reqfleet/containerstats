# containerstats

> [!WARNING]
> **This repository is archived.** The latest code can be found at [`engine-sdk/containerstats`](https://github.com/reqfleet/engine-sdk/tree/main/containerstats).

A lightweight Go library for parsing container resource usage statistics from cgroups. It automatically detects and supports both cgroup v1 and cgroup v2.

[Reqfleet](https://reqfleet.com) currently uses containerstats in production.

## Features

- **Automatic Version Detection:** Seamlessly switches between cgroup v1 and v2 based on the host environment.
- **CPU Metrics:** Retrieves cumulative CPU usage.
- **Memory Metrics:** Retrieves current memory usage (RSS).
- **Zero Dependencies:** Only uses the Go standard library (tests use `testify`).

## Installation

```bash
go get github.com/reqfleet/containerstats
```

## Usage

### Reading CPU Usage

The `ReadCPUUsage` function returns the cumulative CPU usage. Note that units may vary depending on the cgroup version (v2 returns microseconds via `usage_usec`, while v1 typically returns nanoseconds via `cpuacct.usage`).

```go
package main

import (
	"fmt"
	"log"

	"github.com/reqfleet/containerstats"
)

func main() {
	cpu, err := containerstats.ReadCPUUsage()
	if err != nil {
		log.Fatalf("Failed to read CPU usage: %v", err)
	}
	fmt.Printf("Current CPU Usage: %d", cpu)
}
```

### Reading Memory Usage

The `ReadMemoryUsage` function returns the current memory usage in bytes.

```go
package main

import (
	"fmt"
	"log"

	"github.com/reqfleet/containerstats"
)

func main() {
	mem, err := containerstats.ReadMemoryUsage()
	if err != nil {
		log.Fatalf("Failed to read memory usage: %v", err)
	}
	fmt.Printf("Current Memory Usage: %d bytes", mem)
}
```

## Supported Paths

### cgroup v2
- CPU: `/sys/fs/cgroup/cpu.stat` (key: `usage_usec`)
- Memory: `/sys/fs/cgroup/memory.current`

### cgroup v1
- CPU: `/sys/fs/cgroup/cpu,cpuacct/cpuacct.usage`
- Memory: `/sys/fs/cgroup/memory/memory.usage_in_bytes`

## Testing

To run the tests, use the standard Go test command:

```bash
go test ./...
```

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
