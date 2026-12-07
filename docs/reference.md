# NOWPayments integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `nowpayments`
- Class: `Modules\PaymentGateways\Nowpayments\NowpaymentsGateway`
- Installed path: `modules/payment-gateways/nowpayments/NowpaymentsGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. From the Payment Settings > API keys page in your NOWPayments dashboard.
- `ipn_secret` (password), required — IPN Secret Key. Generate it under Store Settings in the dashboard. Without it, callbacks cannot be verified.
- `pay_currency` (text) — Lock to coin. Optional coin ticker such as usdttrc20 or btc. Leave empty to let the customer choose.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
