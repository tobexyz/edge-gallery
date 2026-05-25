# Tasks: Currency Converter Real Data Integration

Plan: `specs/2025-05-25-currency-real-data/requirements.md` and `specs/2025-05-25-currency-real-data/design.md`

## Group 1: Implement Frankfurter API integration
- [ ] Replace mock data with Frankfurter API | `skills/currency-converter/scripts/index.html`
  - **Accept**: Currency converter fetches live rates from api.frankfurter.dev, supports 201 currencies, falls back to cached rates on API failure
  - **Verify**: Manual test - convert EUR to USD, JPY to GBP, and verify the result matches api.frankfurter.dev response
  - **Constraints**: No API key required, no CORS issues, 5s timeout on API calls

## Group 2: Documentation update
- [ ] Update SKILL.md for real data | `skills/currency-converter/SKILL.md`
  - **Accept**: SKILL.md documents that live rates are used from Frankfurter API
  - **Verify**: `grep -i "frankfurter\|live\|real" skills/currency-converter/SKILL.md` returns relevant content
  - **Constraints**: Keep existing examples, add note about supported currencies