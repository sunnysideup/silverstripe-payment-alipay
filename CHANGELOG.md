# Changelog

## [Unreleased] — from 807511a to f7387b3 (2026-11-29)

### Changed
- AliPay payments now read their default status and confirmation messages (Chinese and English) from the AliPay payment's own configuration. Previously they borrowed these settings from the separate Direct Credit payment module.
- The payment status is limited to "pending" or "incomplete". Because this module does not verify payments with the gateway, a payment can no longer be marked successful automatically. Any other configured value falls back to "pending" until the payment is checked manually.
- The amount and currency are now cast to a float and a string before the redirect page is shown.

### Removed
- The module no longer depends on the Direct Credit payment module.
- Payment processing no longer accepts an amount or currency from submitted form data. These now come from the order, with the site currency as the fallback.

### Dependencies
- Dev dependency `sunnysideup/sswebpack_engine_only` changed from `dev-master` to `5.x-dev`. This is not a major version bump, but it moves the dev dependency to the SS5-aligned branch.

### ⚠️ Review carefully
- **Payments:** Payment status handling has changed. Anything that relied on a custom `default_status` (for example one set on the Direct Credit payment class) will now be ignored. Statuses other than pending or incomplete are forced to pending.
- **Payments:** Amounts and currencies are no longer taken from submitted form data. Check that the order always supplies them.
- **Configuration:** The messages and default status must now be configured on the AliPay payment class. Overrides set on the Direct Credit payment class no longer apply.
