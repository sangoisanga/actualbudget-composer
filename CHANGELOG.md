# Changelog

## 2.0.1

### Changed

- Update `grammy` to 1.48.0, `croner` to 11.2.0, `google-auth-library` to 11.4.1, and `@googleapis/gmail` to 22.2.0.
- Build with Mill 1.4.1.

## 2.0.0

### Breaking

- The tool signs in to Actual with a budget API key. It does not use the password.
- `ACTUAL_BUDGET_API_KEY` replaces `ACTUAL_BUDGET_PASSWORD`. The tool does not start without it.
- The Actual server must be version 26.12.0 or later.

### Upgrade

1. Upgrade the Actual server to 26.12.0 or later.
2. In Actual, open **Settings → Security → API keys** and create a key for the budget.
3. In `.env`, remove `ACTUAL_BUDGET_PASSWORD` and set `ACTUAL_BUDGET_API_KEY` to the key.
