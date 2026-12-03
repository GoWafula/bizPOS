# Contributing

Thanks for helping improve bizPOS, a Kenyan point-of-sale fork of [Open Source POS](https://github.com/opensourcepos/opensourcepos).

## Workflow
1. Open or pick an issue. For anything touching payments or tax (M-Pesa, eTIMS), describe the approach first.
2. Branch from `main`: `feat/<topic>`, `fix/<topic>`, `docs/<topic>`.
3. Make small commits using [Conventional Commits](https://www.conventionalcommits.org/) (`feat(mpesa): add C2B confirmation`).
4. Open a pull request. CI must be green and one review is required before merging.

## Local setup
```bash
composer install
npm ci && npx gulp          # build front-end assets
cp .env.example .env        # set database credentials
vendor/bin/phpunit          # needs a MariaDB/MySQL test database (see .env.example: database.tests.*)
```
Docker alternative: `docker compose -f docker-compose.dev.yml up`.

## Standards
- PHP 8.2+, CodeIgniter 4 conventions, PSR-12 style (enforced by PHP CS Fixer in CI).
- Every behaviour change has a test. Payment code needs tests for the failure paths, not only the happy path.
- **Language files:** every locale must contain the same keys as `app/Language/en`, sorted alphabetically (`tests/LanguageFilesTest.php` enforces this). Untranslated keys carry the English text.
- **Payments:** never trust the browser. Verify amounts and receipts server-side, make state changes idempotent, and never log secrets or full phone numbers.
- **Secrets:** credentials live encrypted in settings or in `.env`; never commit either.

## Upstream
`upstream` is `opensourcepos/opensourcepos`. Sync with `git fetch upstream && git merge upstream/master` on a branch, resolve conflicts, run the suite, then PR.
Keep Kenya-specific code in clearly named files (`Mpesa*`, future `Etims*`) so merges stay small.

## Reporting security issues
Do not open a public issue. See [SECURITY.md](SECURITY.md).
