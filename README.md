# Zahava Levy

Principal low-latency C++ and trade-desk systems architect. I design and build the
infrastructure that sits between strategy and the market: the order and execution path,
pre-trade risk and control layers, OMS/EMS and smart order routing, FIX and venue
connectivity, and the validation systems that prove a trading system behaves correctly
before it goes live. Twenty-plus years of production C++ for real-time market data,
pricing, and execution, with Python for research and validation.

Infracta Quantitative Systems (infracta.com).

## Focus

- Low-latency C++, lock-free concurrency, and memory and cache optimization on Linux and NUMA
- Order and execution path, OMS / EMS, smart order routing, FIX 4.2 and venue connectivity
- Pre-trade risk and control engines, with fail-closed design, supervisory override, and audit trails
- Trading-system parity and validation: proving a reimplementation matches its reference trade for trade before production
- Correctness, reproducibility, and engineering rigor under regulatory constraints

## Selected work

- **[low-latency-cpp-examples](https://github.com/zlevy-quant/low-latency-cpp-examples)** — runnable low-latency C++: a lock-free SPSC ring buffer, a zero-allocation object pool, a measured tick-to-trade pipeline, a lock-free vs mutex shootout, and a FIX 4.x encoder/parser. The production low-latency code is private, available on request under NDA.
- **Production trading-systems C++ (real-world, sanitized)** — a broader body of production C++ across the order and execution path: the fail-closed pre-trade risk evaluator, the trade gateway and verdict contract, OMS, event store, fixed-income engine, FIX line, venue gateway, and the async-accept service host with correlation-ID tracing and latency instrumentation. Sanitized and private, available on request under NDA.
- **pretrade-desk** — a compact, dependency-free pre-trade risk engine. A single enforcement boundary runs a chain of fail-closed controls and returns an allow or block verdict with a full audit trail. Type-checked with mypy strict, tested, and run in CI across Python 3.10 to 3.12. The production pre-trade risk engine is private, available on request under NDA.
- **Cross-language strategy parity and validation engine** — a trade-by-trade parity system aligning a PineScript strategy with a Python/Backtrader reimplementation before production cutover. Private, available on request under NDA. Public methodology write-up: [strategy-parity-methodology](https://github.com/zlevy-quant/strategy-parity-methodology).

## Elsewhere

- Website: https://infracta.com
- LinkedIn: https://www.linkedin.com/in/zahavalevy
- Substack: https://therealzahava.substack.com
- Medium: https://medium.com/@therealzahava
- Email: z.levy@infracta.com
- ORCID: 0009-0002-1820-176X
