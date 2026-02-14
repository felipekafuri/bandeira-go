# bandeira-go

Go SDK for [Bandeira](https://github.com/felipekafuri/bandeira) — a self-hosted feature flag service.

## Install

```bash
go get github.com/felipekafuri/bandeira-go
```

Requires Go 1.26+. Zero external dependencies.

## Quick start

```go
package main

import (
    "log"
    "time"

    bandeira "github.com/felipekafuri/bandeira-go"
)

func main() {
    client, err := bandeira.New(bandeira.Config{
        URL:   "http://localhost:8080",  // your Bandeira server
        Token: "your-client-token",      // created in the admin UI
    })
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    // Simple boolean check
    if client.IsEnabled("new-dashboard") {
        // show new dashboard
    }

    // With context for strategy evaluation
    if client.IsEnabled("premium-feature", bandeira.Context{
        UserID: "42",
        Properties: map[string]string{
            "companyId": "7",
            "plan":      "enterprise",
        },
    }) {
        // show premium feature
    }
}
```

## How it works

1. On startup, the client fetches all flags from `GET /api/v1/flags`
2. A background goroutine polls the server every 15 seconds (configurable)
3. `IsEnabled()` evaluates flags from the local cache — zero network latency per check
4. If the server becomes unreachable, the client keeps using the last known state
5. If the client has never connected, all flags default to `false`

The client is safe for concurrent use from multiple goroutines.

## Configuration

```go
client, err := bandeira.New(bandeira.Config{
    // Required
    URL:   "http://localhost:8080",
    Token: "your-client-token",

    // Optional
    PollInterval: 30 * time.Second,   // default: 15s
    HTTPClient:   &http.Client{},     // default: 10s timeout
    Logger:       log.Default(),      // default: standard logger
})
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `URL` | `string` | *required* | Base URL of your Bandeira server |
| `Token` | `string` | *required* | Client API token (create in admin UI under project > API Tokens) |
| `PollInterval` | `time.Duration` | `15s` | How often to fetch flags from the server |
| `HTTPClient` | `*http.Client` | `10s timeout` | Custom HTTP client for proxies, TLS, etc. |
| `Logger` | `*log.Logger` | `log.Default()` | Logger for polling errors |

## API

### `bandeira.New(cfg Config) (*Client, error)`

Creates a new client and starts the background poller. Performs an initial fetch — returns an error if the server is unreachable or the token is invalid.

### `client.IsEnabled(name string, ctx ...Context) bool`

Returns `true` if the flag is enabled. Evaluation logic:

1. Flag not found or `enabled: false` → **OFF**
2. `enabled: true` with no strategies → **ON** for everyone
3. `enabled: true` with strategies → evaluate each strategy. If **any** returns true → **ON** (OR logic between strategies, AND logic between constraints within a strategy)

Without a `Context`, strategies that require context data (like `userWithId` or `gradualRollout`) will evaluate to `false`.

### `client.AllFlags() map[string]bool`

Returns a snapshot of all known flags and their enabled state (does not evaluate strategies).

### `client.Close()`

Stops the background poller. Always call this when shutting down.

## Context

Pass a `Context` to `IsEnabled()` for strategy evaluation:

```go
ctx := bandeira.Context{
    UserID:        "42",
    SessionID:     "sess_abc123",
    RemoteAddress: "192.168.1.100",
    Properties: map[string]string{
        "companyId":  "7",
        "plan":       "enterprise",
        "appVersion": "2.1.0",
    },
}

if client.IsEnabled("my-flag", ctx) {
    // ...
}
```

| Field | Type | Used by |
|-------|------|---------|
| `UserID` | `string` | `userWithId`, `gradualRollout` (default stickiness) |
| `SessionID` | `string` | `gradualRollout` (alternative stickiness) |
| `RemoteAddress` | `string` | `remoteAddress` strategy |
| `Properties` | `map[string]string` | Constraints and custom stickiness keys |

## Strategies

Strategies are configured in the Bandeira admin UI per flag per environment. The SDK evaluates them locally.

### `default`

No parameters. Always returns true. Use when you just need the enabled/disabled toggle.

### `userWithId`

Enables the flag for specific users.

| Parameter | Type | Description |
|-----------|------|-------------|
| `userIds` | `string` | Comma-separated user IDs |

```
Enabled if: context.UserID is in the userIds list
```

### `gradualRollout`

Rolls out to a percentage of users with consistent bucketing (same user always gets the same result).

| Parameter | Type | Description |
|-----------|------|-------------|
| `rollout` | `int` | 0-100 percentage |
| `stickiness` | `string` | Context field to hash: `userId`, `sessionId`, or any property key |
| `groupId` | `string` | Optional salt to avoid flag correlation |

```
Enabled if: hash(stickinessValue + groupId) % 100 < rollout
```

### `remoteAddress`

Enables the flag for specific IP addresses.

| Parameter | Type | Description |
|-----------|------|-------------|
| `ips` | `string` | Comma-separated or newline-separated IPs, supports prefix matching (e.g. `192.168.1.`). Legacy `IPs` key is also accepted. |

## Constraints

Each strategy can have constraints that must ALL pass (AND logic) before the strategy is evaluated. Constraints match a context value against a list of target values.

| Operator | Category | Description |
|----------|----------|-------------|
| `IN` | Set | Value is in list |
| `NOT_IN` | Set | Value is not in list |
| `STR_CONTAINS` | String | Contains substring |
| `STR_STARTS_WITH` | String | Starts with prefix |
| `STR_ENDS_WITH` | String | Ends with suffix |
| `NUM_EQ` | Numeric | Equal |
| `NUM_GT` | Numeric | Greater than |
| `NUM_GTE` | Numeric | Greater than or equal |
| `NUM_LT` | Numeric | Less than |
| `NUM_LTE` | Numeric | Less than or equal |
| `DATE_AFTER` | Date | After ISO-8601 date |
| `DATE_BEFORE` | Date | Before ISO-8601 date |

Constraints also support `inverted` (negate result) and `case_insensitive` (for string operators).

## Example: HTTP middleware

```go
package main

import (
    "net/http"

    bandeira "github.com/felipekafuri/bandeira-go"
)

var flags *bandeira.Client

func main() {
    var err error
    flags, err = bandeira.New(bandeira.Config{
        URL:   "http://bandeira:8080",
        Token: "your-token",
    })
    if err != nil {
        panic(err)
    }
    defer flags.Close()

    http.HandleFunc("/dashboard", dashboardHandler)
    http.ListenAndServe(":3000", nil)
}

func dashboardHandler(w http.ResponseWriter, r *http.Request) {
    userID := r.Header.Get("X-User-ID")

    if flags.IsEnabled("new-dashboard", bandeira.Context{UserID: userID}) {
        // serve new dashboard
        w.Write([]byte("Welcome to the new dashboard!"))
        return
    }

    // serve old dashboard
    w.Write([]byte("Classic dashboard"))
}
```

## Setting up Bandeira

The SDK talks to a running Bandeira server. To get one running:

```bash
# Clone and run with Docker
git clone https://github.com/felipekafuri/bandeira.git
cd bandeira
docker compose up -d
```

Then open `http://localhost:8080`, log in, and:

1. Create a **project** (e.g. "my-app")
2. Create **environments** (e.g. "production", "staging")
3. Create **feature flags** and toggle them per environment
4. Go to **API Tokens** and create a **client** token scoped to an environment
5. Use that token in your SDK config

## License

MIT
