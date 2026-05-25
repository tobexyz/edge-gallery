---
name: currency-converter 
description: Converts monetary amounts between currencies (e.g., USD to EUR). Trigger on requests for exchange rates or price conversions.
---
# Currency Converter

## Instructions
When a user asks to convert currency:
1. Extract the **numerical amount**.
2. Convert symbols to ISO codes (e.g., "€" -> "EUR", "$" -> "USD").
3. Call `run_js` with `index.html`. Provide the following JSON in the `data` field:

**Data Structure:**
- `amount`: (number) The value to convert.
- `from`: (string) Source ISO code.
- `to`: (string) Target ISO code.

## Examples
- User: "1€ to $" 
- Action: Call `run_js` with `{"amount": 1, "from": "EUR", "to": "USD"}`

## Data Source
- Live rates are fetched from api.frankfurter.dev
- Supports 201 currencies
- Caches rates locally for 1 hour
- Falls back to cached rates if API unavailable
