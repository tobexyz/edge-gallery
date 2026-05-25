# Currency Converter: Real Exchange Rate Data

## Context
Current implementation uses hardcoded mock rates for USD/EUR and USD/GBP only. Need to integrate live exchange rates.

## Decision
Use **Frankfurter API** (api.frankfurter.dev) for live exchange rates.

**Why Frankfurter:**
- Free, no API key required
- CORS support (works in browser context)
- 201 currencies supported
- No rate limits (abuse prevention only)
- Open source, can self-host if needed
- Simple REST endpoint: `GET /v2/rate/{from}/{to}`

**Alternatives considered:**
- ExchangeRate-API: Requires key for full access
- Fixer.io: Requires API key
- fawazahmed0/exchange-api: No CORS support

## Technical Approach

### API Integration
```javascript
// Fetch rate from Frankfurter
const response = await fetch(`https://api.frankfurter.dev/v2/rate/${from}/${to}`);
const data = await response.json();
// data: { amount: 1, base: "EUR", date: "2025-05-23", rates: { "USD": 1.09 } }
const rate = data.rates[to];
```

### Fallback Strategy
1. Primary: Frankfurter API
2. Fallback: Cache last known rates in localStorage
3. Error: Return user-friendly error message

### Caching
- Cache rates in localStorage with 1-hour TTL
- Reduces API calls and provides offline fallback

## Interfaces

### Input (unchanged)
```json
{ "amount": 1, "from": "EUR", "to": "USD" }
```

### Output (unchanged)
```json
{ "resultAmount": 1.09, "exchangeRate": 1.09, "currency": "USD" }
```

## Changes to `index.html`
1. Replace `mockRates` object with `fetchRate(from, to)` function
2. Add localStorage caching layer
3. Add error handling with fallback to cached rates
4. Add currency validation (API returns 400 for invalid codes)

## Risks
| Risk | Mitigation |
|------|------------|
| API unavailable | Fallback to cached rates, then error message |
| Invalid currency code | API returns 400, catch and return friendly error |
| Network timeout | 5s timeout, fallback to cache |