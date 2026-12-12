# shop-catalog

The Catalog micro frontend of the shop platform: the product list and product detail pages. The
[Shell](https://github.com/arun9483/shop-shell) loads it on `/catalog`. Requirements and decisions are
in [arun-mfe-platform](https://github.com/arun9483/arun-mfe-platform)
([vision](https://github.com/arun9483/arun-mfe-platform/blob/main/docs/vision.md),
[MVP](https://github.com/arun9483/arun-mfe-platform/blob/main/docs/mvp.md)).

| Folder          | What                                                                     | Port   |
| --------------- | ------------------------------------------------------------------------ | ------ |
| `client/`       | React + single-spa-react MFE, built with Vite, served at `/mfe/catalog/` | —      |
| `fes/`          | Express FES: serves the client, `/api/catalog/*`, health and version     | `3002` |
| `mock-backend/` | Stand-in for the Catalog backend service                                 | `4002` |

## How it loads

The Shell imports `/mfe/catalog/entry.js` on the first visit to `/catalog`. That file is a one-line
re-export of the hashed entry, which holds only the single-spa lifecycles and the route table. The
product list, product detail and test-error pages are lazy chunks; React is a chunk of its own.

| Route                 | Page                                   |
| --------------------- | -------------------------------------- |
| `/catalog`            | Product list                           |
| `/catalog/:id`        | Product detail                         |
| `/catalog/test-error` | Test errors (`?kind=` as in the Shell) |

## Run

Node 24.22.1 or newer and pnpm 11 (`corepack enable`). Copy each `.env.example` to `.env`; the New
Relic values in it are placeholders.

```sh
pnpm install
pnpm build
pnpm start          # FES and mock backend
```

Then run the Shell and open http://localhost:3000/catalog. `shop-router` sends `/mfe/catalog/*`
and `/api/catalog/*` here.

Catalog errors are reported by the Shell's browser agent, so `NEW_RELIC_BROWSER_APP_ID` in
`client/.env` is the Shell's browser application ID; the source maps are uploaded there. The build keeps
them in `client/sourcemaps/`, never in `dist` or an image; `deploy/upload-sourcemaps.sh` uploads them for
one tenant (its `PUBLIC_ORIGIN` and keys), and `deploy/build.sh` runs it when `PUBLIC_ORIGIN` is set.

## Standalone

Run Catalog without the Shell, on the Shell stub
[`@arun-shop/shell-stub`](https://www.npmjs.com/package/@arun-shop/shell-stub):

```sh
pnpm start          # FES and mock backend
pnpm standalone     # the stub on :3102
```

Then open http://localhost:3102/catalog. The stub loads what the Shell loads (design-system CSS, the Inter
font, the Shell's base styles and single-spa) and proxies `/mfe/catalog` and `/api/catalog` to this FES on
`3002`. The code is the same in both modes; only the page around it differs. Add
`--env-file <file>` with the Shell's New Relic browser keys to report errors (see the stub's README).

### With HMR

```sh
pnpm start            # FES and mock backend
pnpm standalone:dev   # the stub on :3102, running this repo's Vite: edits show without a reload
```

One process: the stub runs `client/`'s own Vite with its `vite.config.ts`, so HMR and React Fast
Refresh work on the stub's port. The API still goes to the FES. If port 3102 is taken, pass
`--port <n>`, set `SHELL_STUB_PORT`, or use `--port 0` for any free port.

### In a tenant's brand

```sh
pnpm standalone -- --brand-name orga --brand-seed '#0284c7'
pnpm standalone:dev -- --brand-name orga --brand-seed '#0284c7'
```

The stub uses the `arun` brand unless given a tenant's (MVP-4): the name and seed in that tenant's
`BRAND_NAME` and `BRAND_SEED`, from which its Shell FES makes its brand. Catalog then looks as it does in that
tenant's Shell, in every theme. Catalog needs no code for it: its styles read only the design
system's semantic tokens. `SHELL_STUB_BRAND_NAME` and `SHELL_STUB_BRAND_SEED` override the flags; both
are given, or neither, and a bad value stops the stub at start (see the stub's README).

## Deploy

`.github/workflows/deploy-staging.yml` (paused during MVP-3 phase 2) deploys Catalog to staging on Cloud Run: on every push to `main`
after lint, typecheck and tests pass, or by hand from any branch (**Actions → Deploy to staging → Run
workflow**). It builds the client for staging (uploading its source maps), builds one image for the mock
backend and one for the FES (`deploy/Dockerfile`), deploys the backend as a private service that only
this FES may call, then the FES, and checks the FES is ready. The Shell's Worker is the public entry.

The workflow reads every identifier from GitHub: repository variables `GCP_PROJECT_ID`, `GCP_REGION`,
`GCP_WIF_PROVIDER`, `GCP_DEPLOYER`; `staging` environment variables `PUBLIC_ORIGIN`,
`NEW_RELIC_BROWSER_APP_ID`; and the secret `NEW_RELIC_USER_API_KEY`. No Google key is stored: GitHub
Actions signs in with workload identity federation.

## Check

```sh
pnpm lint && pnpm typecheck && pnpm test
```

## Login (MVP-2)

Off by default: without `AUTH_ENABLED=true`, Catalog is MVP-1 unchanged.
[shop-mfe-platform](https://github.com/arun9483/shop-mfe-platform)'s `docker/compose.sso.yaml` turns it on
on Docker. The Shell logs users in; Catalog only checks
([MVP-2](https://github.com/arun9483/arun-mfe-platform/blob/main/docs/mvp-2-sso.md)).

| Part        | What it does                                                                                                                                                                                                                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FES gate    | `/mfe/catalog/entry.js` and `/api/catalog/*` need a valid `shop_at` from the Shell's login client (`LOGIN_CLIENT_ID=shell-fes`) and a Catalog role: `401` or `403` otherwise. Hashed files and `version.json` stay public. The FES has no client of its own; it asks the backend's `/me`, reused for 15 s |
| Backend     | Checks the token, then the user's session, account and Catalog roles at the IdP with its own service access token, reused for 15 s; `GET /me`                                                                                                                                                             |
| Shared code | `@arun-dev/server` (`/http`, `/auth`) and `@arun-dev/client`, from [arun-web-foundation](https://github.com/arun9483/arun-web-foundation)                                                                                                                                                                 |
| Client      | Every API call goes through the `401` → refresh → retry wrapper (`apiFetch` from `@arun-dev/client`, in `client/src/auth.ts`). A user without a Catalog role sees the Shell's "no access" message instead of Catalog                                                                                      |

**Settings.** `mock-backend/.env` holds `OIDC_CLIENT_ID=catalog-backend` and `OIDC_CLIENT_SECRET`, this server's
copy of `CATALOG_BACKEND_SECRET` in `keycloak/.env`: the two must match. Docker adds the rest.

**Only the adapter knows Keycloak.** ESLint refuses Keycloak's endpoints and claim names in this repository:
only `@arun-dev/server/auth/keycloak` knows Keycloak (ADR 0004).

**Standalone without an IdP.** Development only: start the FES and backend with `AUTH_DEV_BYPASS=true`,
`AUTH_DEV_USER_SUB` and `AUTH_DEV_USER_ROLES` (e.g. `catalog-viewer`), then the stub as usual. Every request acts as
that user; every response carries `X-Auth-Dev-Bypass: true`; the servers refuse to start with the bypass when
`NODE_ENV=production` or on Cloud Run (`K_SERVICE`).

```sh
AUTH_DEV_BYPASS=true AUTH_DEV_USER_ROLES=catalog-viewer pnpm start
pnpm standalone
```

## Products for other backends (MVP-2)

With login on, the backend also answers `GET /service/products?ids=mug,kettle` with names and prices, for other
backends only (ADR 0005 in arun-mfe-platform):

- The caller sends its own service access token. It must carry `catalog-backend` in `aud` and the API role
  `catalog-api:read-products`, which Catalog grants in `keycloak/grants.yaml` (today: Cart's backend). A user's
  token, or a service without the role, is refused (`401`, `403`).
- The user the call is for comes in `X-Shop-User-Sub` and is only recorded for tracing. The user's own Catalog
  roles are not checked: product names and prices are not the user's data, and a user without a Catalog role
  still sees them in their cart.
- On Docker only Catalog's backend and the backends it grants share a network (`catalog-api`).

## Identity provider settings

`keycloak/shop-catalog.yaml` holds this repository's settings in the shop's identity provider (Keycloak realm `shop`):
the `catalog-backend` client, Catalog's user roles and API roles, and who holds them, including other units' backends. [shop-mfe-platform](https://github.com/arun9483/shop-mfe-platform) applies it on Docker when single
sign-on runs, together with every other repository's file. Roles are granted through this repository's own groups. `keycloak/grants.yaml` grants Catalog's API roles to other units' service accounts, so the two files list everyone who may use Catalog. Copy `keycloak/.env.example` to `keycloak/.env` and set a random secret. Nothing in this repository reads it yet; see
[MVP-2](https://github.com/arun9483/arun-mfe-platform/blob/main/docs/mvp-2-sso.md).
