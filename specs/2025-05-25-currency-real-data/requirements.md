# Currency Converter: Real Exchange Rate Data

## Problem Statement
The current currency converter skill uses hardcoded mock exchange rates (USD/EUR, USD/GBP only). Users need accurate, real-time exchange rates for all major currencies.

## Goals
- Replace mock data with live exchange rate API
- Support all major currencies (30+ currencies)
- Handle API failures gracefully with fallback
- Maintain existing skill interface (same input/output structure)

## Non-Goals
- Unit tests (explicitly out of scope per user request)
- Currency symbol detection (already works)
- Historical rate data

## Success Metrics
- All 30+ major currencies supported
- API response time < 500ms
- Graceful degradation when API unavailable

## Constraints
- Must work in browser context (no server-side proxy)
- Free API with no API key required
- CORS support required