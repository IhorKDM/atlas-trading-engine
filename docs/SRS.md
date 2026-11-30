# Atlas — Software Requirements Specification

**Version:** 0.1.0  
**Status:** Draft  
**Target milestone:** v0.1.0 — Core Matching Engine

## 1. Purpose

Define the functional requirements, quality attributes, constraints and correctness criteria for the Atlas electronic exchange matching engine.

## 2. System Scope

Atlas is a simulated, single-instrument electronic matching engine implementing deterministic price-time priority.

The initial version processes orders sequentially in memory without network connectivity or persistent storage.

## 3. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Accept buy and sell limit orders. | Must |
| FR-002 | Assign a unique order identifier to each accepted order. | Must |
| FR-003 | Reject invalid prices, quantities and order sides without modifying the order book. | Must |
| FR-004 | Match compatible orders using price-time priority. | Must |
| FR-005 | Support full and partial order execution. | Must |
| FR-006 | Store unfilled limit order quantities in the order book. | Must |
| FR-007 | Cancel active orders using their identifiers. | Must |
| FR-008 | Generate an execution record for each trade. | Must |
| FR-009 | Provide the best bid and best ask when available. | Must |
| FR-010 | Provide aggregated quantities at active price levels. | Should |

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-001 | Identical ordered input events shall produce identical logical outputs and order book state. |
| NFR-002 | Prices and quantities shall use integer representations with defined ranges. |
| NFR-003 | Arithmetic shall prevent or detect invalid overflow and underflow. |
| NFR-004 | The core engine shall support automated unit testing independently of external services. |
| NFR-005 | Performance benchmarks shall document their workload, hardware, compiler and configuration. |
| NFR-006 | The project shall support macOS ARM64 and Linux x86-64 builds. |
| NFR-007 | Public interfaces and major architectural decisions shall be documented. |
| NFR-008 | The initial implementation shall prioritise correctness and maintainability before optimisation. |

## 5. Matching Rules

1. Buy orders receive priority at higher prices.
2. Sell orders receive priority at lower prices.
3. Orders at the same price receive FIFO priority according to acceptance sequence.
4. A buy limit order can match a sell order when its limit price is greater than or equal to the sell price.
5. A sell limit order can match a buy order when its limit price is less than or equal to the buy price.
6. Trades execute at the resting order's price.
7. Partially filled resting orders retain their original queue priority.
8. Fully executed orders are removed from the active order book.
9. Unfilled quantities of incoming limit orders rest in the book until execution or cancellation.

## 6. System Invariants

- INV-001: Every active order has positive remaining quantity.
- INV-002: Accepted order identifiers are unique within an engine session.
- INV-003: Executed quantity cannot exceed original quantity.
- INV-004: Each trade executes equal quantities on its buy and sell sides.
- INV-005: FIFO priority is preserved within each price level.
- INV-006: Fully executed or cancelled orders cannot execute again.
- INV-007: The resting order book is not crossed after processing an order.
- INV-008: Original quantity equals executed, remaining and cancelled quantities combined.

## 7. Acceptance Criteria

### AC-001 — Full execution

Given a resting sell order of 100 units at price 1000 ticks, when a buy order of 100 units at price 1000 ticks arrives, the engine shall generate a trade of 100 units and remove both orders from active storage.

### AC-002 — Partial execution

Given a resting sell order of 100 units, when a compatible buy order of 40 units arrives, the resting sell order shall retain 60 units and its original priority.

### AC-003 — Price priority

Given two resting sell orders at different prices, a compatible incoming buy order shall execute against the cheaper sell order first.

### AC-004 — Time priority

Given two resting orders at the same price, the earlier accepted order shall execute first.

### AC-005 — Cancellation

Given an active order, a valid cancellation request shall remove its remaining quantity from the order book.

### AC-006 — Invalid order

Given an order with zero quantity, the engine shall reject the order without modifying the order book.

### AC-007 — Deterministic processing

Given the same initial state and ordered input sequence, repeated executions shall produce identical logical trade records and final book state.

## 8. Constraints

- Modern C++20 or C++23.
- CMake-based build system.
- Single-threaded matching core in the initial implementation.
- No real-money trading or live exchange connectivity.
- No persistence or networking in the first milestone.

## 9. Future Requirements

- Multiple instruments.
- Binary network protocols.
- Market data publication.
- Event journaling and deterministic recovery.
- Pre-trade risk management.
- Bounded memory allocation.
- Concurrent event pipelines.
- Performance profiling and optimisation.

## 10. Verification Strategy

Requirements shall be verified using unit tests, integration tests, invariant checks, sanitizers, deterministic replay tests and reproducible performance benchmarks as appropriate.