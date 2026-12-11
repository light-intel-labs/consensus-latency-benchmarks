# Asynchronous Consensus Buffering — Simulation Benchmarks (BIT-XXXX)

Reference Architecture: [opentensor/bits#46](https://github.com/opentensor/bits/pull/46) | RFC Issue: [opentensor/bits#45](https://github.com/opentensor/bits/issues/45)

## Problem Statement
Rigid epoch evaluation windows penalize honest validators and miners experiencing transient network jitter (100ms–200ms) while remaining vulnerable to oscillation ("ping-pong") and weight-poisoning attacks.

## 8-Epoch Stress Test Results

| Node Profile | Network Behavior | Standard Rigid Window | Dual-Track Buffer + Anti-Gaming Shield |
| :--- | :--- | :--- | :--- |
| **`honest_node`** | Transient lag in Loops 2–3, full recovery in Loop 4 | **Slashed** (False-Positive) | **Protected** (`1.0` weight restored) |
| **`gamer_node`** | Oscillation exploit (2 lags, 1 healthy ping-pong) | **Bypassed** (Counter resets) | **Isolated** (`EXTINCT` / `0.0` weight at Loop 8) |
| **`poison_node`** | Online (`healthy=True`) with `0.85` consensus deviation | **Delayed** (High emission leak) | **Neutralized** (Exponential decay to `0.0` weight) |

## Key Architectural Highlights
- **SHA-256 Commit-Hash Binding:** Binds inference task IDs and response payloads at L1 dispatch so asynchronous L2 consensus verification cannot be spoofed or replayed.
- **Anti-Oscillation Strike Shield:** Tracks cumulative strike scores across epochs to detect and isolate ping-pong attacks while forgiving honest nodes after sustained healthy streaks.
- **Dual-State Extinction Decay:** Applies exponential emission decay across both `ACTIVE` and `JAIL` states, closing the grace-buffer poisoning bypass.

## Integration & Commercial Licensing
Designed as a drop-in wrapper around validator `set_weights` loops without altering underlying subnet incentive logic. For private staging evaluation or institutional validator licensing, reach out via [opentensor/bits#45](https://github.com/opentensor/bits/issues/45).

