# HOMOFY.

**Less noise. Better things.**

A full-stack commerce concept for everyday essentials. Discover products, build a basket, place a demo order, and manage the store from an admin dashboard. A clean storefront on top, real transactional SQL underneath.

Inspired by my university e-commerce coursework. This is a new, AI-assisted portfolio implementation, not the original coursework source.

## Interface previews

The downloadable project archive includes three screenshots of the storefront, shopping basket and admin studio in `docs/`. These show the standalone mock preview with fictional products and test accounts. The screenshot files are not yet included in this repository.

## What it does

- Eight illustrated products across clothing, home, sports and electronics.
- Search, category filters, price sorting, product details and quantity controls.
- Demo account registration, sign-in, sign-out and customer-specific order history.
- Server-side checkout validation, stock deduction and transactional order creation.
- Admin-only inventory/price changes and order status management, including cancellation and stock restoration.
- Responsive interface. No real payments, shipping addresses or personal information required.

## Under the hood

React 18 (functional components and hooks), CSS, Node.js 22+, Express 4, REST API, and SQLite using Node's built-in `node:sqlite` module. Original SVG product illustrations. Prices use integer pence. `src/store.js` owns business logic, SQL and account sessions; `src/server.js` owns HTTP; `public/app.js` owns UI. Node's built-in HTTP server is also supported for testing the same handler.

### Frontend state and request handling

- `useState` manages the UI and uses functional updates for basket changes.
- `useEffect` loads the catalogue and current session on mount, with cleanup for stale responses and notification timers.
- `useContext` shares basket and account state across `ProductCard` and `Bag`.
- `useRef` tracks in-flight requests to prevent repeated checkout submissions while an order is being placed.
- Explicit loading and retry states handle initial API failures. Once checkout succeeds, the basket is cleared even if refreshing the order history fails. The server remains responsible for stock and authorisation checks. This client-side guard is not a substitute for server-side idempotency.

```mermaid
flowchart LR
  C[React storefront] --> A[HTTP REST API]
  D[Admin studio] --> A
  A --> B[Business logic and authorization]
  B --> S[(SQLite)]
```

Five relational tables: products, users, sessions, orders and order_items. Parameterized queries and transactions protect data integrity; customer and administrator access is enforced on the server.

## Run locally

Install Node.js 22.13+ and npm. From the repository root:

```sh
npm install
npm start
```

Visit http://127.0.0.1:8080/ in your browser. The first run creates a local SQLite database and prints a randomly generated demo administrator passphrase once. The admin handle is `demo-admin`. Keep the generated passphrase private. For a customer account, choose a fictional handle and a unique demo passphrase of at least 12 characters. Stop the server and remove the local `data/` directory to reset all demo data.

`npm run start:core` starts the same HTTP handler without Express; the installed React dependencies are still required to render the UI.

## API

| Method | Route | Access |
| --- | --- | --- |
| GET | /api/products | Public catalogue |
| GET | /api/me | Current session |
| POST | /api/register, /api/login, /api/logout | Account lifecycle |
| GET, POST | /api/orders | Signed-in customer orders |
| GET | /api/admin/orders | Admin only |
| PATCH | /api/admin/products/:id | Admin only |
| PATCH | /api/admin/orders/:id | Admin only |

Mutating requests require the `X-Demo-Request: 1` header and reject foreign origins. JSON requests are bounded. Prices are calculated on the server, not trusted from the client.

## Tests

```sh
npm test
```

Nine passing tests cover account hashing, login, sessions, transaction rollback, inventory changes, role checks, order isolation and HTTP API behavior. Tested using Node.js 22.16 and actual SQLite, with the built-in HTTP server. The standalone mock UI was exercised in Chromium for browsing, filtering, registration, basket, order placement, admin updates and mobile layout. It used the locally available React 16 runtime, which is not included in this repository. npm registry access was unavailable during development, so the Express / React 18 dependency installation and integrated browser workflow still need local verification. The later hooks refactor passed Node syntax checking and a local mock-hook smoke check for loading/retry, basket quantity limits, and duplicate checkout prevention with a failed post-order refresh. The full React 18 browser flow has not been re-tested. No dependency lockfile was generated.

## Security and scope

Educational, localhost-only demo. Passwords are salted and hashed with scrypt; session tokens are random and stored hashed, with HttpOnly and SameSite cookies. SQL is parameterized. Admin permissions are enforced server-side. No payment gateway, delivery data, real customer data, cloud keys, telemetry or outbound application requests. `.gitignore` excludes local databases, dependency folders, environment files and logs. Do not deploy publicly as-is: production use needs current dependency review, TLS, Secure cookies, stronger rate limiting, monitoring, account recovery, CSRF review, privacy review and operational testing. Use only fictional credentials; no real purchases are possible.

## Next steps

Install and verify the pinned dependencies, add a lockfile and CI, then extend the catalogue, product management and accessibility checks. A real payment integration would be a separate, reviewed feature.
