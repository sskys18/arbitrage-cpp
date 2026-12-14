# Arbitrage Bot

`arbitrage-cpp` is a small C++17 and CMake starter repository named for algorithmic arbitrage trading. The current code is only a buildable skeleton: it does not connect to an exchange, implement an arbitrage strategy, manage orders, or place trades.

## Current architecture

The project currently has three relevant parts:

- `CMakeLists.txt` configures a C++17 executable named `arbitrage_bot`, gathers `.cpp` files from `src/`, exposes the `include/` directory, enables compiler warnings, and defines an install target.
- `src/main.cpp` is the application entry point. It prints startup, running, and shutdown messages. The component initialization and main application loop are not implemented.
- `include/common.hpp` defines basic aliases for prices, quantities, and order IDs, plus a small `Result` type and error codes.

There are no implemented network, configuration, messaging, strategy, order-management, or metrics modules in the current source tree. The project should not be used for trading.

## Requirements

- CMake 3.14 or later.
- A C++17-compatible compiler.

No additional library dependency is declared by the current CMake project.

## Build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

The executable is written to `build/bin/arbitrage_bot`. Run it with:

```bash
./build/bin/arbitrage_bot
```

In the current skeleton, it only prints messages indicating that the bot is starting, running, and shutting down. It does not start a trading loop.

To install the executable under a chosen prefix:

```bash
cmake --install build --prefix install
```

## Development status

This repository provides the initial CMake target and common types, not a working arbitrage system. Exchange connectivity, market-data handling, strategy evaluation, risk controls, order lifecycle management, configuration, shutdown behavior, and tests still need implementation before the application can be considered useful for live or simulated trading.


