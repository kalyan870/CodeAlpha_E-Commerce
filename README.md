# CodeAlpha E-Commerce

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://codealpha-ecommerce-seven.vercel.app)

🌐 **Live App:** [https://codealpha-ecommerce-seven.vercel.app](https://codealpha-ecommerce-seven.vercel.app)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2FCodeAlpha_E-Commerce&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/CodeAlpha_E-Commerce) [![Primary language](https://img.shields.io/badge/Primary%20language-Dockerfile-2563eb?style=flat-square)](https://github.com/kalyan870/CodeAlpha_E-Commerce) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://codealpha-ecommerce-seven.vercel.app)

A browser storefront and FastAPI API for a sample catalog, shopping cart, and orders. Clerk owns shopper identity; the API verifies Clerk session tokens. Neon stores products and orders. Product images are URL references only, so this prototype has no file-upload flow and does not use R2.
**Live link:** [https://codealpha-ecommerce-seven.vercel.app](https://codealpha-ecommerce-seven.vercel.app)

## Live preview

![Live screenshot of CodeAlpha E-Commerce](docs/screenshots/live-preview.png)

[Open the live app →](https://codealpha-ecommerce-seven.vercel.app)

## Storefront preview

The live catalog below uses seeded demo products from the public deployment.

![ShopWave storefront showing catalog filters and seeded product cards](docs/screenshots/shopwave-storefront.webp)

## Architecture

![CodeAlpha_E-Commerce architecture map](docs/images/codealpha-e-commerce-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/codealpha-e-commerce-architecture.svg)


```mermaid
flowchart LR
  S[Shopper] --> UI[Browser storefront]
  UI -->|Clerk session token| API[FastAPI]
  API -->|Verify token| C[Clerk]
  API -->|Server-only DATABASE_URL| N[Neon PostgreSQL]
  N --> P[(Products and orders)]
```

## Configure Neon and Clerk

1. Create a Clerk application and enable the sign-in methods you want.
2. Create a Neon PostgreSQL database.
3. Apply [`backend/migrations/0001_initial.sql`](backend/migrations/0001_initial.sql) in Neon SQL Editor or with `psql`.
4. Copy `backend/.env.example` to `backend/.env`; configure the Clerk publishable key, secret key, JWT public key, authorized frontend origins, Neon `DATABASE_URL`, and your administrator's Clerk user ID.
5. Keep `CLERK_SECRET_KEY`, `CLERK_JWT_KEY`, and `DATABASE_URL` in the backend only. The publishable key is returned through `/api/public-config` and is safe for the browser.

The former local-password user database is removed. Existing user rows cannot be safely mapped to Clerk identities automatically. Admin access is granted only to IDs in `ADMIN_CLERK_USER_IDS`.

## Local run and checks

Set the environment in `backend/.env`, then install and run:

```bash
python -m pip install -r backend/requirements-dev.txt
cd backend
uvicorn app.main:app --host 0.0.0.0 --port 7860
pytest -q
```

For tests and local development only, set `DATABASE_URL=sqlite:///./local-test.db`; the app creates and seeds that SQLite demo database. Production requires Neon and the checked-in migration. Configure the hosting environment with the same server-side variables before deploying.

This is a learning storefront, not a production payment system. It does not process payments.
