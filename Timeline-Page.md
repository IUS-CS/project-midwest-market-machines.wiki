# Project Timeline

This document summarizes the timeline of Simple Trade across all five sprints, from initial concept to final presentation. Each sprint entry links to the full ceremony minutes for that sprint.

---

## Sprint 1 Prototype & Foundation

**Period:** Early February 2026  
**Ceremony minutes:** [sprint1.md](https://github.com/IUS-CS/project-midwest-market-machines/blob/main/docs/sprint1.md)

The team met for about and hour and discussed ideas for project direction, with a stock/crypto tracker and an MCP server for AI integration with creative desktop apps being the main contenders. The tracker concept was chosen because cryptocurrency exchanges are open 24/7, free APIs exist, and the product would be visually demonstrable.

**Completed this sprint:**
- Launched the project website landing page.
- Built a backend API prototype in C++ using Binance's WebSocket feed.
- Wrote agile planning documents: personas, usage scenarios, and user stories.
- Established the project's GitHub repository, Discord integration, and Kanban board.

**Key decisions:**
- Cryptocurrency chosen over stocks due to 24/7 availability and free API access.
- UI to be built in the browser (JavaScript/HTML/CSS), portable to React later.
- Windows 10/11 targeted for the prototype.
- Local LLM integration identified as a later stretch goal.

---

## Sprint 2 Charts & Real-Time Data

**Period:** Late February Mid March 2026  
**Ceremony minutes:** [sprint2.md](https://github.com/IUS-CS/project-midwest-market-machines/blob/main/docs/sprint2.md)

The team connected the React frontend to the C++ backend and introduced real-time candlestick charts.

**Completed this sprint:**
- Candlestick chart component receiving live price data from the backend WebSocket.
- Integrated vcpkg for C++ library management, simplifying backend installation.
- Refactored and commented both frontend and backend code.
- Added Vitest as a frontend testing framework; wrote the first SmokeTest for the C++ backend.

**Key decisions:**
- Transitioned frontend to React.
- Established a clearer 1 branch per issue workflow.
- Adopted a time-tracking tool for sprint velocity visibility.

---

## Sprint 3 Paper Trading Infrastructure

**Period:** Late March Mid April 2026  
**Ceremony minutes:** [sprint3.md](https://github.com/IUS-CS/project-midwest-market-machines/blob/main/docs/sprint3.md)

The team designed and implemented a paper trading layer without relying on any Binance paper trading API, as none exists for Binance US

**Completed this sprint:**
- Integrated shadcn/ui component library into the frontend.
- Added a chatbox UI shell in preparation for LLM integration.
- Built the holdings table displaying the user's current positions.
- Created a CSV-based trade persistence layer (`holdings.csv`, `transactionHistory.csv`).
- Built out `ExchangeClient` and its test suite; mocking tests completed by end of sprint.
- Added starter test files for all major frontend components.

**Key decisions:**
- Paper trading implemented internally no external API or login required.
- Historical price data for the top five coins to be shipped with the application.
- The app fills the gap between shipped historical data and the present using Binance's live API.
- Minimum portfolio display defined: quantity owned, purchase price/date, and current returns.

---

## Sprint 4 LLM Integration & Test Coverage

**Period:** Mid Late April 2026  

The team completed the LLM chat integration, finalized the holdings table, delivered historical data to the frontend, and brought all test layers to completion.

**Completed this sprint:**
- Connected the chatbox to a live LLM call originally planned, Gemini Lite / Gemma model, went with Qwen2.5-1.5b local.
- Finished the holdings table with functional buy/sell buttons.
- Completed the WebSocket pipeline streaming historical candlestick data to the frontend.
- Fixed chart visibility charts remain mounted rather than unmounting when the user switches coins.
- Completed `DatabaseHandlerTest` CTest suite covering CSV persistence and WebSocket delivery.
- Completed Playwright component and E2E test suites for the frontend.
- Expanded Vitest unit tests to cover all major components.

**Key decisions:**
- Automated trading deferred as a stretch goal; not completed this sprint.
- Cumulative portfolio value display deferred to Sprint 5 stretch scope.

---

## Sprint 5 Polish, Documentation & Presentation

**Period:** Late April 2026 

The final sprint focused on merging outstanding work, completing all documentation, and preparing the technical demo.

**Completed this sprint:**
- Merged all open feature branches and resolved PR debt.
- Published frontend component documentation (Watchlist, ShowPrice, CandlestickChart, ChatBox, useCryptoSocket).
- Updated architecture page of wiki with a current PlantUML class diagram.
- Confirmed end-to-end application startup on a clean Windows machine.
- Rehearsed and finalized the presentation and technical demo.

---

## Feature Progression Summary

| Feature | Introduced | Completed |
|---|---|---|
| Backend WebSocket (C++) | Sprint 1 | Sprint 2 |
| Candlestick chart (React) | Sprint 2 | Sprint 2 |
| Watchlist / coin selector | Sprint 2 | Sprint 3 |
| Vitest framework | Sprint 2 (Feb 25) | Sprint 4 |
| SmokeTest (C++ / CTest) | Sprint 2 (Feb 25) | Sprint 2 |
| ExchangeClient + tests | Sprint 2 (Mar 10 11) | Sprint 3 (Mar 31) |
| Frontend component tests (Vitest) | Sprint 3 (Mar 29) | Sprint 4 (Apr 29) |
| Paper trading / CSV persistence | Sprint 3 | Sprint 4 |
| Historical data delivery | Sprint 3 | Sprint 4 |
| LLM chat integration | Sprint 3 (UI shell) | Sprint 4 |
| DatabaseHandler tests (CTest) | Sprint 5 | Sprint 5  |
| Playwright component + E2E tests | Sprint 5 | Sprint 5 |
| Automated test coverage | Sprint 2 | Sprint 4 |
| Architecture documentation | Sprint 3 (draft) | Sprint 5 |
| LLM chat Finalization | Sprint 3 (UI shell) | Sprint 5 |
| API / component documentation / Wiki, and presentation | Sprint 5 | Sprint 5 |
