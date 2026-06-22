# E-Commerce Platform — Frontend

The customer- and admin-facing **Angular single-page application (SPA)** for the E-Commerce Microservices Platform. It provides catalog browsing, search, cart, checkout, order history, reviews, and an administrator area. All server communication goes through the **API gateway** over REST/HTTPS, carrying a JWT bearer token issued by **Keycloak**.

---

## Technology stack

| Area | Choice |
|---|---|
| Framework | Angular (standalone components) |
| Auth | Keycloak (OAuth2 / OIDC) — login, token handling, route guards |
| API access | REST over HTTPS via the API gateway |
| Hosting | Static build on Amazon S3, served via CloudFront |
| Build | `ng build --configuration production` |

The frontend is a static Angular build; it never talks to services directly — only through the gateway.

---

## Features

- **Catalog** — browse products (name, price, image, stock status) with pagination and sorting
- **Product detail** — description, images, availability, reviews and aggregate rating
- **Search** — keyword search with category and price-range filters (OpenSearch-backed)
- **Cart** — add/update/remove items with per-item and total prices; cart persists per customer (Redis) and survives re-login
- **Checkout** — shipping address, payment, and confirmation; starts the checkout saga
- **Orders** — order history and per-order status tracking; cancel while cancellable
- **Reviews** — submit ratings/reviews (for purchased products) and read them on product pages
- **Admin area** — manage products, categories and inventory; view and update orders; moderate reviews

---

## Prerequisites

- Node.js (LTS) and npm
- Angular CLI (`npm install -g @angular/cli`)
- The backend stack running locally (see the backend README) — gateway + Keycloak must be reachable

---

## Getting started (local)

```bash
# 1. Install dependencies
npm install

# 2. Make sure the backend is up (gateway on http://localhost:8080, Keycloak on http://localhost:8081)
#    See the backend README: `docker compose up`

# 3. Run the dev server
ng serve

# App: http://localhost:4200
```

---

## Configuration

Environment configs select the API base URL and Keycloak settings per environment:

```
src/environments/
├── environment.ts          # local  → gateway at http://localhost:8080, Keycloak at http://localhost:8081
└── environment.prod.ts     # prod   → gateway behind CloudFront/ALB, prod Keycloak realm
```

Typical values:

```ts
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:8080',
  keycloak: {
    url: 'http://localhost:8081',
    realm: 'ecommerce',
    clientId: 'ecommerce-frontend',
  },
};
```

> Only configuration changes between local and prod — the application code is the same.

---

## Authentication flow

1. The app redirects unauthenticated users to **Keycloak** for login (OAuth2/OIDC).
2. On success, Keycloak issues a **JWT**; the app stores it and attaches it as a bearer token on API requests.
3. **Route guards** protect customer and admin routes; the admin area requires the `admin` role.
4. The gateway validates the JWT on every protected request and rejects invalid/expired tokens.

---

## Build & deploy

```bash
# Production build
ng build --configuration production
# Output: dist/<app-name>/
```

Deployment (handled by the frontend CI/CD workflow):

1. Build the Angular app.
2. Upload `dist/` to the **Amazon S3** bucket.
3. **Invalidate CloudFront** so users get the new build.

CloudFront + S3 serve the static app; **Route 53 + ACM** provide the domain and TLS.

---

## Project structure (suggested)

```
src/
├── app/
│   ├── core/          # auth, interceptors (JWT), guards, API services
│   ├── shared/        # reusable components, models, pipes
│   ├── catalog/       # product list + detail, search
│   ├── cart/          # cart page + state
│   ├── checkout/      # address, payment, confirmation
│   ├── orders/        # order history + status
│   ├── reviews/       # review submission + display
│   └── admin/         # product/inventory/order management, review moderation
├── environments/
└── assets/
```

---

## Quality notes

- **Responsive** across desktop and mobile screen sizes
- Basic **accessibility** practices: keyboard navigation, labels, sufficient contrast
- Targets modern evergreen browsers
