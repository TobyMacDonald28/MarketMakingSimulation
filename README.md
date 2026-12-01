# Multithreaded C++ / Python Trading Engine

A high-performance limit order book (LOB) matching engine written in modern C++17, with trading bots running on their own threads and a Python strategy layer embedded through pybind11.

Achieves **~7.5M operations per second** with **84ns median** and **<500ns p99 latency** on a single-threaded mixed market-maker workload (see Benchmarking below), while guaranteeing that no bot can ever spend cash it doesn't have or sell stock it doesn't hold.

---

## 🚀 Key Features

- **Core matching engine** — Price levels kept in `std::map` (bids sorted high→low, asks low→high) with a FIFO `std::list` per level, enforcing strict price-time priority. An `std::unordered_map` from order ID to list iterator gives O(1) cancels and replaces.
- **Risk-checked settlement** — Every fill is capped at what the buyer can afford and what the seller actually holds, and cash and inventory are updated in the same critical section as the match, so balances stay consistent under concurrent trading.
- **Thread-safe concurrency** — Each bot runs its own decision loop on a separate thread against one shared book. All book access goes through a single `std::mutex` (public methods lock, internal helpers don't, which avoids recursive-lock deadlocks), and order IDs come from an `std::atomic` counter.
- **Embedded Python via pybind11** — The C++ executable hosts an embedded CPython interpreter and calls Python strategy objects directly, releasing the GIL on the main thread and re-acquiring it only for the duration of each Python call. A small `engine_backend` extension module exposes the C++ `MarketState` struct to Python.
- **LLM-driven agent** — `AgenticTrader` turns a rolling 10-tick window of book data into features and asks an LLM (via the Groq API) for a `BUY` / `SELL` / `HOLD` decision, returned as JSON constrained to a Pydantic schema.
- **Steppable bots** — Every bot exposes `makeDecision()` / `tick()` so it can be stepped one decision at a time (this is how the unit tests drive them), alongside the threaded `runLoop()` used by the live simulation.

---

## 🤖 Trading Bots

| Bot | Logic lives in | Strategy |
|---|---|---|
| `MarketMaker` | C++ | Quotes a bid and an ask symmetrically around the mid price with a configurable spread, sizing each side to half its cash / half its inventory and replacing its previous quotes every cycle. |
| `MomentumTrader` | Python signal, C++ execution | Python compares the best bid to its 5-tick moving average and returns `BUY` / `SELL` / `HOLD`; C++ then posts a passive order just outside the touch. |
| `RandomTrader` | C++ | Sends randomly sized, aggressively priced orders on a random side, providing noise flow that the other bots trade against. |
| `AgenticTrader` | Python (LLM) | Sends mean/std of bid and ask, volumes, position and cash to `openai/gpt-oss-20b` on Groq and executes the structured decision (side, price, quantity) it gets back. |

The default simulation in `main.cpp` runs 3 market makers, 6 momentum traders, 1 random trader and 1 agentic trader.

---

## 📁 Project Structure

```text
MarketMakingSimulation/
├── CMakeLists.txt           # Build targets: engine, tests, benchmark, Python module
├── .gitignore               # Ignores build/, venv/, .env, etc.
├── requirements.txt         # Python dependencies
├── cpp_engine/              # Core C++ execution engine
│   ├── main.cpp             # Entry point; starts the interpreter and spawns bot threads
│   ├── order_book.hpp       # LOB class, Order / TraderAccount / MarketState structs
│   ├── order_book.cpp       # Matching, cancels, replaces and settlement
│   ├── traders.hpp          # Trader base class and bot declarations
│   ├── traders.cpp          # Bot implementations and calls into Python
│   ├── bindings.cpp         # pybind11 module exposing MarketState to Python
│   ├── benchmark.cpp        # Throughput / latency benchmark
│   ├── test_engine.cpp      # Unit tests for the order book
│   └── test_traders.cpp     # Unit tests for the market maker
└── python_brain/
    └── traders.py           # Python MomentumTrader and LLM AgenticTrader
```

---

## 🛠️ Prerequisites

- **C++ compiler** with C++17 support (tested with Apple Clang and GCC)
- **CMake** 3.14 or higher
- **Python** 3.x with development headers
- **Groq API key** — `python_brain/traders.py` reads `GROQ_API_KEY` when it's imported, so the simulation won't start without one

pybind11 is installed from `requirements.txt`; CMake finds it through `python -m pybind11 --cmakedir`, so no submodule is needed.

---

## 🏗️ Build Instructions

**1. Clone the repository**

```bash
git clone https://github.com/TobyMacDonald28/MarketMakingSimulation.git
cd MarketMakingSimulation
```

**2. Set up the Python virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate
pip install -r requirements.txt
```

**3. Add your Groq API key** in a `.env` file in the repository root (it is git-ignored):

```bash
echo "GROQ_API_KEY=your_key_here" > .env
```

**4. Configure and build the C++ engine** — keep the venv active so CMake picks up its Python and pybind11:

```bash
mkdir build && cd build
cmake ..
make
```

---

## 🏃‍♂️ Running the Simulation

Run the engine from the `build` directory (the bots load their Python code from `../python_brain`) with the virtual environment active:

```bash
source ../venv/bin/activate
./TradingEngine
```

While it runs, type `p` to print the current order book or `exit` to stop the bot threads and quit.

---

## 🧪 Testing

The unit tests cover matching on both sides of the book, partial fills, insufficient-funds and insufficient-stock handling, and the market maker's quoting and inventory limits. They use `assert`, so build without `-DCMAKE_BUILD_TYPE=Release` (which defines `NDEBUG`) when running them:

```bash
cd build
./OrderBookTests
./TraderTests
```

---

## ⏱️ Benchmarking

A standalone benchmark measures throughput and latency percentiles (p50/p99/p99.9) for passive adds, cancels, aggressive fills, multi-level sweeps, market data reads, and a mixed market-maker workload on 1–8 threads. It is always compiled with `-O3`. Pass an optional op count (default 1,000,000):

```bash
cd build
make OrderBookBenchmark
./OrderBookBenchmark 1000000
```

Results depend on hardware; the headline figures at the top come from the `mixed workload (1 thread)` row. Throughput is measured on a separate untimed pass, and per-op latencies include ~20–40ns of clock overhead.

---

## 🔭 Design Notes & Next Steps

- **One lock for the whole book.** A single mutex keeps matching and settlement simple and correct, but it serialises every bot, so aggregate throughput falls as threads are added. Per-side locking or a single-writer order queue would be the next step.
- **Floating-point prices.** Price levels are keyed on `double`; integer tick prices would remove any risk of two "equal" prices landing on separate levels.
- **LLM latency.** `AgenticTrader` makes a network call on every decision, so its reaction time is bounded by the API rather than the engine.
