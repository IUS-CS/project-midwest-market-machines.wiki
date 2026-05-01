## Project Architecture

### Data Flow Overview

Data originates in the C++ backend (`Binance_Websockets`), which maintains two WebSocket servers:

| Port | Purpose |
|------|---------|
| 8080 | Live Kline (candlestick) stream from Binance |
| 8081 | Database operations - historical data, holdings, transactions |

The React frontend connects to both servers. `useCryptoSocket` is the central data hub that processes incoming messages and distributes data to display components via `App.jsx`.

<img width="1229" height="487" alt="image" src="https://github.com/user-attachments/assets/110e0d90-0660-4e79-9bc5-ae771507b7af" />


```
@startuml
skinparam classAttributeIconSize 0
skinparam monochrome true

package "State Coordinator" {
  class App {
    - currentCoin : string = "BTCUSDT"
    + setCurrentCoin(coin : string) : void
    --
    uses: useCryptoSocket
    renders: Navbar, Watchlist, ShowPrice,
             CandlestickChart, PurchasesTable, ChatBox
  }
}

package "Data Hook" {
  class useCryptoSocket <<hook>> {
    - price : number | null
    - latestCandle : Candle | null
    - holdings : Holding[]
    - transactions : Transaction[]
    - combinedHistory : Candle[]
    --
    + price : number | string
    + latestCandle : Candle
    + holdings : Holding[]
    + transactions : Transaction[]
    + historicalCandles : Candle[]
    + trade(type : string, quantity : number) : void
  }
}

package "Display Components" {
  class Watchlist {
    + onCoin : (coin: string) => void
    + currentCoin : string
    --
    coins : string[] = [BTCUSDT, ETHUSDT,
                        ADAUSDT, XRPUSDT,
                        DOTUSDT, UNIUSDT]
  }

  class ShowPrice {
    + price : number | string
    + coin : string
  }

  class CandlestickChart {
    + coin : string
    + latestCandle : Candle
    + historicalCandles : Candle[]
    --
    chartRef : LightweightChart
    seriesRef : CandlestickSeries
  }

  class Navbar {
    (no props)
  }

  class ChatBox {
    - isOpen : boolean
    - messages : Message[]
    - input : string
    - isTyping : boolean
    --
    + getLLMResponse(msg : string) : Promise<string>
    + handleSend() : void
  }

  class PurchasesTable {
    + columns : ColumnDef[]
    + data : Holding[]
  }
}

package "Data Types" {
  class Candle <<interface>> {
    + time : number
    + open : number
    + high : number
    + low : number
    + close : number
  }

  class Holding <<interface>> {
    + coin : string
    + price : number
    + quantity : number
    + dataType : string
  }
}

' Relationships
App --> useCryptoSocket : "calls hook"
App --> Watchlist : "renders / passes setCurrentCoin"
App --> ShowPrice : "passes price, coin"
App --> CandlestickChart : "passes coin, latestCandle, historicalCandles"
App --> Navbar : "renders"
App --> ChatBox : "renders"
App --> PurchasesTable : "passes columns, holdings"

useCryptoSocket ..> Candle : "produces"
useCryptoSocket ..> Holding : "produces"
CandlestickChart ..> Candle : "consumes"
PurchasesTable ..> Holding : "consumes"

Watchlist --> App : "calls onCoin callback"

@enduml

```
---

### Component Responsibility Summary

| Component | Responsibility |
|-----------|---------------|
| `App.jsx` | State coordinator. Owns `currentCoin`, wires all components together. |
| `useCryptoSocket` | WebSocket hub. Connects to both backend ports, builds candle data, exposes `trade()`. |
| `Watchlist` | Coin selector. Renders clickable list; fires `onCoin` callback on selection. |
| `ShowPrice` | Price display. Renders the current coin name and latest close price. |
| `CandlestickChart` | Chart renderer. Manages `lightweight-charts` lifecycle; updates live on new candles. |
| `ChatBox` | AI chat interface. Floating widget; calls LLM API (stubbed in Sprint 4). |
| `Navbar` | Top navigation bar. Logo and placeholder links. |
| `PurchasesTable` | Holdings table. Renders `shadcn/ui` DataTable from holdings array. |


### Backend Diagram

<img width="1354" height="1147" alt="image" src="https://github.com/user-attachments/assets/b792a3b6-6382-420a-a377-e504c3dfa0a8" />
