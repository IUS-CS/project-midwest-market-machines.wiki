# Simple Trade Project Wiki

> **Simple Trade** is a desktop crypto trading application for Windows and Linux with live charts, a watchlist of coins, AI-assisted cryptocurrency paper trading and portolio tracking, all on one device. It streams live market data from Binance, renders historical and real time candlestick charts, and records paper trades entirely on your local machine while communicating with Binance, no cloud, no API key required.

>The app supports six major cryptocurrencies: Bitcoin (BTC), Ethereum (ETH), Cardano (ADA), XRP, Polkadot (DOT), and Uniswap (UNI).
---
## Key features
| Component | Responsibility |
|-----------|---------------|
| `Watchlist` | The watchlist shows supported coins at a glance. Click any coin to switch the chart and price display instantly |
| `Live Charts` | Simple Trade displays a live candlestick chart for the selected coin, built with Kline candles for better technical analysis. |
| `Trade Buttons` | Use the **Buy** and **Sell** buttons to record trades for the coin selected. Simple trade tracks each transaction so your portfolio and holdings stay up to date as you trade |
| `Holdings tracking` | The holdings table shows what coins you currently own, and the price you bought them for |
| `CandlestickChart` | Chart renderer. Manages `lightweight-charts` lifecycle; updates live on new candles. |

---
Who Simple Trade is for
Simple Trade is designed for anyone who wants a lightweight, private desktop trading workspace. It is a good fit if you:

    Want live crypto market data without a browser or web app
    Prefer keeping your trading activity entirely on your own machine
    Are learning how to read candlestick charts and track a portfolio

## Installation

### Prerequisites

Simple Trade requires that you have [Node.js](https://nodejs.org/en/download) and [CMAKE](https://cmake.org/) v3.24 or greater installed. For windows development, you will need nmake and its dependencies - notably Visual Studio.


Confirm the following tools are installed before building:

```bash
node -v        # Node.js required
npm -v         # npm required
cmake --version  # CMake v3.24 or later required
```

- **Node.js and npm** - [nodejs.org/en/download](https://nodejs.org/en/download)
- **CMake** - [cmake.org/download](https://cmake.org/download/) or via your system package manager

### Building

1. Navigate to the `MarketUI` directory for the project.
2. If on Windows - ensure your ExecutionPolicy is set to allow scripts to be run from the terminal. You may use `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` to accomplish this.
3. Run the following commands on PowerShell if you're on Windows, or Bash if you're on Linux:

PowerShell

```PowerShell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass # Included from Step 2.
npm install --legacy-peer-deps                             # Install but ignore peer dependency conflicts.
npm run build                                              # Build the frontend to `dist/index.html`
```

Bash

```bash
npm install
npm run build                                 # Build the frontend to `dist/index.html`
```

Then, in the project's root directory, run the following commands:

PowerShell

```PowerShell
# Set current dir as source, build dir to ./build/, and compile/run the app
cmake -S . -B build/
cmake --build build/
cd build
./Binance_Websockets.exe
```

Bash

```bash
cmake -S . -B build/                          # Set ./build/ as the build diretory, and build to it.
cd build/
make                                          # Make Binance_Websockets.cpp and other files.
./Binance_Websockets.exe                      # Run the application.
```

The application opens and begins streaming live market data from Binance immediately. No login or configuration is required.

---
---
