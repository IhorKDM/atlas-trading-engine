# Atlas — Project Charter

**Version:** 0.1.0  
**Status:** Draft  
**Project type:** Educational electronic trading infrastructure

## 1. Project Vision

Design and implement a deterministic, low-latency electronic exchange matching engine using modern C++ and professional software engineering practices.

## 2. Objectives

- Implement an accurate price-time priority matching engine.
- Develop a modular and maintainable software architecture.
- Measure and optimise latency, throughput and memory usage.
- Implement automated testing and continuous integration.
- Investigate modern concurrency and networking techniques.
- Support deterministic event replay and failure recovery.
- Produce comprehensive technical documentation.

## 3. Initial Scope

- Single-instrument order book.
- Buy and sell limit orders.
- Price-time priority matching.
- Full and partial order execution.
- Order cancellation.
- Execution reports.
- Unit tests and reproducible benchmarks.

## 4. Future Scope

- Multiple instruments.
- Market orders and additional order types.
- Binary network protocols.
- Market data publication.
- Event journaling and recovery.
- Pre-trade risk controls.
- Concurrent event processing.
- Trading strategy simulation.
- Linux-specific performance optimisation.

## 5. Out of Scope

- Real-money trading.
- Live exchange connectivity.
- Real customer accounts.
- Regulatory certification.
- Production financial infrastructure deployment.

## 6. Engineering Principles

1. Correctness before optimisation.
2. Measure performance before changing architecture.
3. Prefer simple designs until complexity is justified.
4. Make architectural decisions explicit.
5. Maintain automated and reproducible verification.
6. Design for predictable behaviour and controlled failure.
7. Preserve a clear and meaningful version-control history.

## 7. Definition of Success

A documented, tested and benchmarked trading engine demonstrating professional C++ software engineering, algorithmic design, systems programming, performance analysis and maintainability.