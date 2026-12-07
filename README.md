# NOWPayments for MyBill

Crypto payments in 300+ coins through NOWPayments, confirmed by a signed IPN callback and a payment status check.

This is the official NOWPayments payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- NOWPayments website: https://nowpayments.io
- NOWPayments API documentation: https://documenter.getpostman.com/view/7907941/S1a32n38

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, INR, SGD, ZAR, BRL, NGN, TRY and AED

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **NOWPayments** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the NOWPayments credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| IPN Secret Key | password | Yes |
| Lock to coin | text | No |

- **API Key** — From the Payment Settings > API keys page in your NOWPayments dashboard.
- **IPN Secret Key** — Generate it under Store Settings in the dashboard. Without it, callbacks cannot be verified.
- **Lock to coin** — Optional coin ticker such as usdttrc20 or btc. Leave empty to let the customer choose.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-nowpayments/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
