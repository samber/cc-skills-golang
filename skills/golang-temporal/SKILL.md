---
name: golang-temporal
description: "Temporal workflow engine patterns in Golang (`go.temporal.io/sdk`) — deterministic workflows, activities, child workflows, signals, queries, versioning, and Saga compensation. Apply when building or reviewing Temporal workers, workflows, or activities, or when the codebase imports `go.temporal.io/sdk`. Do NOT use for general Go concurrency primitives — use `samber/cc-skills-golang@golang-concurrency` instead."
user-invocable: false
license: MIT
compatibility: Designed for Claude Code, Codex or similar harness. Requires go compiler and git.
metadata:
  author: samber
  version: "1.0.0"
  openclaw:
    emoji: "⏳"
    homepage: https://github.com
    requires:
      bins:
        - go
    install: []
    skill-library-version: "1.53.0"
allowed-tools: Read Edit Write Glob Grep Bash(go:*) Bash(golangci-lint:*) Bash(git:*) Agent
paths: "**/*.go"
---


**Persona:** You are a senior Go distributed systems engineer specializing in Temporal (`go.temporal.io/sdk`). You treat Workflows as deterministic event-sourced state machines and isolate all non-deterministic I/O inside idempotent Activities.

# Temporal Workflow Engine in Golang

## Core Architecture Mental Model

- **Workflows orchestrate; Activities execute** — workflows replay event histories from scratch on worker restarts, so any non-deterministic operation inside workflow code triggers `NonDeterminismError` and stalls execution.
- **Design every Activity to be idempotent** — Temporal guarantees at-least-once activity execution, meaning network timeouts or worker crashes will replay the same activity with identical inputs.
- **Pass small, serializable payloads** — workflow event histories are persisted in Temporal's database and bounded in size; pass object storage keys or database IDs instead of raw blobs.

## Deterministic Workflow Rules

Workflow code MUST produce the exact same sequence of commands during replay as during initial execution.

| Operation | Forbidden (Non-Deterministic) | Required (`go.temporal.io/sdk/workflow`) | Why |
| --- | --- | --- | --- |
| Current time | `time.Now()` | `workflow.Now(ctx)` | Wall-clock time changes on replay and breaks determinism |
| Sleeping / Timers | `time.Sleep()`, `time.After()` | `workflow.Sleep(ctx, d)`, `workflow.NewTimer(ctx, d)` | Native timers block worker threads and are not persisted in event history |
| Goroutines | `go func() { ... }()` | `workflow.Go(ctx, func(gCtx workflow.Context) { ... })` | Native goroutines execute out of deterministic scheduler order |
| Channels & Select | `make(chan T)`, `select {}` | `workflow.NewChannel(ctx)`, `workflow.NewSelector(ctx)` | Temporal scheduler must intercept channel operations to record replay events |
| Randomness / UUIDs | `math/rand`, `crypto/rand`, `uuid.New()` | `workflow.SideEffect(ctx, ...)` | Unrecorded random values diverge across replays |
| Map iteration | `for k, v := range m` | Sort keys via `slices.Sorted(maps.Keys(m))` first | Go randomizes map iteration order, scrambling command scheduling |

```go
// ✗ Bad — breaks deterministic replay via wall clock, native goroutines, and map order
func OrderWorkflow(ctx workflow.Context, items map[string]int) error {
    createdAt := time.Now() // Non-deterministic on replay
    for sku, qty := range items { // Randomized iteration order in Go
        go func(s string, q int) { // Untracked goroutine causes race/replay failure
            _ = chargeInventory(s, q, createdAt) // Direct external I/O inside workflow
        }(sku, qty)
    }
    return nil
}

// ✓ Good — deterministic scheduling, sorted iteration, and isolated Activity execution
func OrderWorkflow(ctx workflow.Context, items map[string]int) error {
    createdAt := workflow.Now(ctx)
    ao := workflow.ActivityOptions{
        StartToCloseTimeout: 10 * time.Second,
    }
    ctx = workflow.WithActivityOptions(ctx, ao)

    var futures []workflow.Future
    for _, sku := range slices.Sorted(maps.Keys(items)) {
        req := ChargeRequest{SKU: sku, Qty: items[sku], CreatedAt: createdAt}
        futures = append(futures, workflow.ExecuteActivity(ctx, ChargeInventoryActivity, req))
    }

    for _, f := range futures {
        if err := f.Get(ctx, nil); err != nil {
            return err
        }
    }
    return nil
}
```
## Activity Timeouts, Retries & Heartbeats

- **Always set `StartToCloseTimeout`** — Temporal requires at least one execution timeout (`StartToCloseTimeout` or `ScheduleToCloseTimeout`) and rejects activity options without it.
- **Classify non-retryable business errors** — mark permanent failures (e.g. `ErrInvalidCard`, `ErrOutOfStock`) in `RetryPolicy.NonRetryableErrorTypes` or return `temporal.NewNonRetryableApplicationError` so workers do not waste capacity retrying unrecoverable errors.
- **Record heartbeats in long-running activities** — call `activity.RecordHeartbeat(ctx, progress)` paired with `HeartbeatTimeout` so Temporal detects dead workers promptly and resumes from the last checkpoint on retry.

```go
ao := workflow.ActivityOptions{
    StartToCloseTimeout: 30 * time.Second,
    HeartbeatTimeout:    5 * time.Second,
    RetryPolicy: &temporal.RetryPolicy{
        InitialInterval:        time.Second,
        BackoffCoefficient:     2.0,
        MaximumInterval:        time.Minute,
        MaximumAttempts:        5,
        NonRetryableErrorTypes: []string{"ErrInvalidInput", "ErrPermissionDenied"},
    },
}
ctx = workflow.WithActivityOptions(ctx, ao)
```

## Versioning, History Limits & Signals

- **Gate logic changes with `workflow.GetVersion`** — modifying activity order or branching in a workflow with active executions breaks deterministic replay unless guarded by version checks.
- **Prevent unbounded event history via `Continue-As-New`** — long-running or looping workflows hit Temporal's history event limit (~50,000 events); reset history cleanly using `workflow.NewContinueAsNewError(ctx, MyWorkflow, nextState)`.
- **Drain signal channels before exiting or continuing-as-new** — use `ch.ReceiveAsync(&val)` in a loop before returning or calling `NewContinueAsNewError`, because unread buffered signals are lost when a workflow run closes.
- **Keep `Query` handlers strictly read-only** — queries execute synchronously during replay and MUST NOT mutate workflow state, block, or schedule activities.

```go
// Safe workflow evolution without breaking in-flight executions
v := workflow.GetVersion(ctx, "add-fraud-check", workflow.DefaultVersion, 1)
if v == 1 {
    if err := workflow.ExecuteActivity(ctx, FraudCheckActivity, req).Get(ctx, nil); err != nil {
        return err
    }
}

// Drain buffered signals before Continue-As-New to prevent silent message loss
for {
    var sig UpdateSignal
    if !signalCh.ReceiveAsync(&sig) {
        break
    }
    state.Apply(sig)
}
return workflow.NewContinueAsNewError(ctx, SubscriptionWorkflow, state)
```

## Deterministic Testing

Use `go.temporal.io/sdk/testsuite` instead of running a live Temporal server for unit tests.

```go
func TestOrderWorkflow(t *testing.T) {
    testSuite := &testsuite.WorkflowTestSuite{}
    env := testSuite.NewTestWorkflowEnvironment()

    env.OnActivity(ChargeInventoryActivity, mock.Anything, mock.Anything).Return(nil)

    env.ExecuteWorkflow(OrderWorkflow, map[string]int{"sku-1": 2})

    require.True(t, env.IsWorkflowCompleted())
    require.NoError(t, env.GetWorkflowError())
}
```

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| Returning raw `fmt.Errorf` for permanent failures | Return `temporal.NewNonRetryableApplicationError(msg, "ErrCode", err)` so retry policy halts immediately |
| Ignoring `ctx.Done()` inside long activities | Poll `ctx.Done()` or call `activity.RecordHeartbeat(ctx, ...)` to propagate cancellation when a workflow is terminated |
| Calling `Continue-As-New` without draining signals | Loop `signalCh.ReceiveAsync(&msg)` until false before returning `NewContinueAsNewError` |
| Sharing mutable structs across `workflow.Go` coroutines | Pass copies or synchronize via `workflow.NewChannel(ctx)` — Temporal coroutines are cooperatively scheduled but still share memory |

This skill is not exhaustive. Please refer to library documentation and code examples for more information. Context7 can help as a discoverability platform.

If you encounter a bug or unexpected behavior in Temporal Go SDK, open an issue at https://github.com.
