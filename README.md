# bizPOS

A web-based point of sale for Kenyan retail, built on [Open Source POS](https://github.com/opensourcepos/opensourcepos) (OSPOS) with
**direct Safaricom M-Pesa (Daraja) payments** and a roadmap for Airtel Money, bank payments and **KRA eTIMS**. No third-party payment gateway.

![PHPUnit](https://github.com/GoWafula/bizPOS/actions/workflows/phpunit.yml/badge.svg) ![Coding Standards](https://github.com/GoWafula/bizPOS/actions/workflows/main.yml/badge.svg) ![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

## Status

| Capability | State |
| --- | --- |
| Core POS (sales, stock, customers, reports, receipts) | Inherited from OSPOS 3.4.x |
| M-Pesa STK Push from the register, verified callback, receipt on printed receipts | Implemented, **sandbox-tested only in unit tests** |
| M-Pesa C2B (till/paybill confirmations), reconciliation job, refunds | Planned |
| Airtel Money, bank payments | Planned |
| KRA eTIMS invoicing | Planned |

See [docs/MPESA.md](docs/MPESA.md) for how the M-Pesa integration works and its safeguards.

## Quick start (development)

```bash
git clone https://github.com/GoWafula/bizPOS.git && cd bizPOS
composer install
npm ci && npx gulp
cp .env.example .env              # set database.default.* and CI_ENVIRONMENT=development
docker compose -f docker-compose.dev.yml up    # or use your own PHP 8.2+ and MariaDB/MySQL
```

Open the app, log in (default `admin` / `pointofsale`, **change it immediately**), then enable M-Pesa under *Config → M-Pesa*.
You need a [Daraja](https://developer.safaricom.co.ke) developer account and a public HTTPS URL for callbacks (a tunnel such as ngrok works while developing).

## Testing

```bash
vendor/bin/phpunit
```
The suite needs a MariaDB/MySQL test database (see `database.tests.*` in `.env.example`). CI runs it on several PHP and database versions.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
Never commit credentials, `.env` files, or real customer data.

## Upstream, license and credits

This project is a fork of OSPOS by jekkos, objecttothis, odiea and contributors, released under the [MIT License](LICENSE).
The original copyright notices are retained as the license requires. The original README is kept in [docs/UPSTREAM_README.md](docs/UPSTREAM_README.md).
Please consider supporting the upstream project that makes this possible.
