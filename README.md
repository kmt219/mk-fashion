# Parampara

Parampara is the storefront and admin dashboard for a women's traditional-wear label: lehengas, sarees, kurtas and accessories. It is a pnpm and Turborepo monorepo holding a Next.js front end, a NestJS admin API on Postgres through Prisma, and a small FastAPI service meant for size recommendations.

The project is part built. The admin API is real and usable. Search, payments, stock handling and the ML service are stubs or missing. The "What works today" and "What is not built yet" sections below are the honest status, not the plan.

## What is in the repo

```
website/
  apps/frontend      Next.js 14: storefront, admin dashboard, Sanity Studio, Keystatic
  apps/api           NestJS admin API, Prisma schema and migration
  apps/ml-service    FastAPI service with a health check and a mocked size endpoint
  docker/dev.yml     Postgres, Redis and Elasticsearch for local development
  BACKEND_IMPLEMENTATION_PLAN.md   Build plan written before most of the API existed
  MK_Fashion_Admin_Plan.html       Admin dashboard design notes
  SANITY_DEPLOYMENT.md             Note on the Sanity-only storefront
```

## How the pieces fit

- **Storefront** (`apps/frontend`, route group `(storefront)`): reads products and categories from **Sanity** with GROQ queries in `src/lib/storeApi.ts`, not from the NestJS API. Category pages are thin wrappers over `StoreCatalog`. The product page is a client component with an image carousel, tabs, a lightbox and a WhatsApp enquiry link.
- **Admin dashboard** (`apps/frontend/app/admin`): talks to the NestJS API through `src/lib/adminApi.ts`. The base URL comes from `NEXT_PUBLIC_API_BASE_URL`, with `http://localhost:4000/api/v1` as the localhost fallback. `src/lib/adminAuth.ts` keeps the JWT in `localStorage` and clears it on a 401 or 403.
- **Admin API** (`apps/api`): NestJS 10, global prefix `api/v1`, Prisma 5 on Postgres. Modules: auth, products, orders, operations (categories, customers, coupons, reviews, content, settings, analytics), uploads, health.
- **ML service** (`apps/ml-service`): FastAPI with `GET /health` and `POST /api/v1/recommend-size`, which currently returns a fixed size `M` with a confidence score. The API only calls it from its dependency health check. It has no container in `docker/dev.yml`.

The storefront and the admin therefore run on two different data sources today: Sanity for the shop, Postgres for the dashboard.

## Stack

| Layer | What it uses |
| --- | --- |
| Front end | Next.js 14 (app router), React 18, TypeScript, Tailwind CSS |
| CMS | Sanity (studio mounted at `/studio`), Keystatic for local content files |
| UI | TanStack Query and Table, Recharts, zustand, framer-motion, lucide-react |
| API | NestJS 10, Prisma 5, PostgreSQL, bcryptjs, passport-jwt, class-validator |
| ML | FastAPI, pydantic; scikit-learn, sentence-transformers and pandas are in `requirements.txt` but unused so far |
| Tooling | pnpm workspaces, Turborepo, Docker Compose for Postgres, Redis and Elasticsearch |

## Running it locally

You need Node 20 or newer, pnpm 9 or newer, and Docker.

```bash
cd website
pnpm install
docker compose -f docker/dev.yml up -d
```

API:

```bash
cd apps/api
cp .env.example .env        # set DATABASE_URL and JWT_SECRET
pnpm prisma:generate
pnpm db:migrate
pnpm db:seed                # creates the admin user from ADMIN_SEED_*
pnpm dev                    # http://localhost:4000/api/v1
```

`DATABASE_URL` and `JWT_SECRET` are the only variables the API refuses to start without. `db:seed` creates the admin account from `ADMIN_SEED_EMAIL` and `ADMIN_SEED_PASSWORD`, whose defaults are in `.env.example`, so change them before this is public.

Front end:

```bash
cd apps/frontend
cp .env.example .env.local  # Sanity project id and dataset
# add NEXT_PUBLIC_API_BASE_URL=http://localhost:4000/api/v1 for the admin dashboard
pnpm dev                    # http://localhost:3000
```

The storefront needs a Sanity project with the `product` document before it renders products. The document schemas are in `apps/frontend/sanity/schemas`, and the project wiring is in `sanity.cli.ts` and `sanity.config.ts`.

ML service, optional since only the health check talks to it:

```bash
cd apps/ml-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```

## What works today

Admin API:

- JWT login for admin users (`POST /admin/auth/login`), plus `GET /admin/auth/me` and `POST /admin/auth/change-password`. Passwords are bcrypt hashed, inactive admins are refused, and login and password changes write to `AuditLog`.
- Products: public list and by-slug lookup, admin list, create, update and delete. Creating a product also writes its slug, SKU, first image and an `InventoryItem`.
- Categories: one level of children, full CRUD, with delete guards while children or products still point at the category.
- Orders: public `POST /orders` prices the order from the database, not from the client, inside a transaction. It upserts the customer, stores the address, and creates an `UNPAID` cash-on-delivery payment row. Admin list, detail and status update.
- Customers: list with order counts and total spend, detail with addresses, orders and reviews, and an edit form for name, phone, city and status.
- Coupons: CRUD plus a public `GET /coupons/validate` that checks active flag, expiry and max uses.
- Reviews: approved reviews per product in public, public submission, admin moderation and delete.
- Content blocks and store settings, including the WhatsApp number with a digit check, and `GET /admin/analytics`, which aggregates revenue, 30 and 14 day charts, category revenue and top products.
- Image upload at `POST /admin/uploads/product-image`, images only, 5 MB limit.
- Health: `GET /health` and `GET /health/dependencies`. Postgres, Elasticsearch and the ML service are actually probed; Redis reports `unknown`.

Storefront and admin UI:

- Storefront home, category pages for lehengas, sarees, kurtas and accessories, and product pages, all rendering from Sanity, with the WhatsApp enquiry link driven by the `storeSettings` document.
- Admin pages for products, orders, customers, categories, promotions, reviews, analytics and settings that read and write through the API.
- Sanity Studio at `/studio` and Keystatic at `/keystatic`.

## What is not built yet

- **Search**: there is no Elasticsearch client in the API. `es:reindex` is an `echo`. Product listing is a full table read, and nothing in the API paginates.
- **Payments**: no gateway, no webhook, no signature check. Every order is created as cash on delivery.
- **Stock**: `InventoryItem` exists and is written when a product is created, but placing an order never checks or decrements it, so the shop can oversell.
- **Coupons and totals in checkout**: the validate endpoint exists, but `POST /orders` ignores coupons, shipping and tax. `grandTotal` is the subtotal.
- **Roles**: `ADMIN`, `MANAGER` and `VIEWER` exist in the schema and in the JWT payload, but every admin route only checks that the token is valid. There is no role guard, so a `VIEWER` can delete products.
- **ML service**: one hard-coded response, no model, no caller besides the health check.
- **Redis**: configured and health-checked as `unknown`; no client is wired in.
- **Tests**: none. There is no jest config, no spec files, and `turbo run test` has nothing to run.
- **Storefront checkout**: there is no cart or checkout in the front end. Buying goes through a WhatsApp link, so `POST /orders` is not reachable from the UI.
- **Uploads directory**: the upload handler writes to `./uploads`, which is not in the repo and is not created on boot, so the first upload fails until that folder exists.
- **Order numbers**: `MK-<timestamp>-<random 0-999>` can collide, and the unique index would then return a 500.
- **Rate limiting**: none on `POST /admin/auth/login`.

## API routes

Public: `GET /`, `GET /health`, `GET /health/dependencies`, `GET /products`, `GET /products/:slug`, `GET /categories`, `GET /content/:key`, `GET /products/:productId/reviews`, `POST /reviews`, `GET /coupons/validate`, `POST /orders`, `GET /store/whatsapp`.

Admin, bearer token required: `/admin/auth/*`, `/admin/products*`, `/admin/categories*`, `/admin/orders*`, `/admin/customers*`, `/admin/coupons*`, `/admin/reviews*`, `/admin/content*`, `/admin/settings*`, `/admin/analytics`, `/admin/uploads/product-image`.

## Data model

`prisma/schema.prisma` defines `AdminUser`, `Category`, `Product`, `ProductImage`, `InventoryItem`, `Customer`, `CustomerAddress`, `Order`, `OrderItem`, `Payment`, `Shipment`, `Review`, `Coupon`, `ContentBlock`, `StoreSetting` and `AuditLog`, with enums for admin roles and statuses, product status, order status, payment status, review status and coupon type. One migration, `20260831085310_init`, creates all of it.

## Notes

- `BACKEND_IMPLEMENTATION_PLAN.md` was written before most of this code. Its "Current Reality" section is out of date: the schema, the migration and most of the modules it lists as missing now exist. Read it as history.
- `MK_Fashion_Admin_Plan.html` is design notes for the admin dashboard.
- Some of the history came in through pull requests from a collaborator's fork, which is why `git log` shows more than one author.
- There is no licence file yet.
