# OutDry

[![CI](https://github.com/akorovai/outdry/actions/workflows/ci.yml/badge.svg)](https://github.com/akorovai/outdry/actions/workflows/ci.yml)

An online store for outdoor clothing and accessories. Customers browse and filter products, keep a wishlist, place orders and leave reviews. Administrators manage the catalogue, discounts and stock.

**Stack:** Java 21 · Spring Boot 3.4 · Spring Security · PostgreSQL · Azure Blob Storage · React 18 · TypeScript · Vite · Docker · Kubernetes

## Architecture

```mermaid
flowchart LR
    browser([Browser]) --> nginx

    subgraph frontend[Frontend container]
        nginx["nginx"] --- spa["React app"]
    end

    nginx -->|/api| security

    subgraph backend[Spring Boot backend]
        security["JWT filter and roles"] --> modules["Products, cart, orders,<br/>wishlist, reviews, addresses"]
        security --> auth["Accounts and tokens"]
    end

    modules --> pg[(PostgreSQL)]
    auth --> pg
    modules -->|product images| blob[(Azure Blob Storage)]
    auth -->|activation and recovery| smtp[/SMTP server/]
```

### Placing an order

```mermaid
sequenceDiagram
    actor C as Customer
    participant W as React app
    participant A as Backend
    participant D as PostgreSQL

    C->>W: Log in
    W->>A: POST /api/auth/authenticate
    A-->>W: Access token (15 min) and refresh token (7 days)
    C->>W: Add to cart
    W->>A: POST /api/shopping-cart/items
    C->>W: Check out
    W->>A: POST /api/orders
    A->>D: Read the cart
    alt Not enough stock or an empty cart
        A-->>W: Error
    else Everything is available
        A->>D: Reduce stock and save the order
        A-->>W: Order in progress
    end
```

### Data model

```mermaid
erDiagram
    USER }o--o{ ROLE : has
    USER ||--o{ ADDRESS : saves
    USER ||--o{ CART_ITEM : fills
    USER ||--o{ WISHLIST_ITEM : keeps
    USER ||--o{ ORDER : places
    USER ||--o{ REVIEW : writes
    USER ||--o{ EMAIL_TOKEN : receives
    USER ||--o| REFRESH_TOKEN : holds
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "sold as"
    PRODUCT ||--o{ CART_ITEM : "added as"
    PRODUCT ||--o{ WISHLIST_ITEM : "saved as"
    PRODUCT ||--o{ REVIEW : gets
    COLOR ||--o{ PRODUCT : describes
    TYPE ||--o{ PRODUCT : groups
```

## API

38 endpoints, grouped by module:

```mermaid
pie showData
    title REST endpoints by module
    "Products" : 14
    "Authentication" : 7
    "Wishlist" : 5
    "Addresses" : 4
    "Shopping cart" : 4
    "Orders" : 2
    "Reviews" : 2
```

| Base path | What it does |
|---|---|
| `/api/auth` | Registration, email activation, login, token refresh, password recovery |
| `/api/products` | Catalogue, filters, similar and discounted products, images, stock by size |
| `/api/shopping-cart` | Items and quantities |
| `/api/wishlist` | Saved products |
| `/api/orders` | Checkout and order history |
| `/api/reviews` | Ratings and comments |
| `/api/addresses` | Delivery addresses |

## Quick start with Docker Compose

```bash
cp .env.example .env      # then fill it in
docker compose up --build
```

Open `http://localhost:8080`. Image upload needs an Azure Storage connection string, and activation emails need an SMTP account.

## Run on Kubernetes

You need Docker, `kubectl` and a local cluster. The example uses [kind](https://kind.sigs.k8s.io/).

```bash
kind create cluster --name outdry
docker build -t outdry/backend:local backend
docker build -t outdry/frontend:local frontend
kind load docker-image outdry/backend:local outdry/frontend:local --name outdry

cp k8s/overlays/local/secrets.env.example k8s/overlays/local/secrets.env   # then fill it in
kubectl apply -k k8s/overlays/local
kubectl -n outdry wait --for=condition=Available deployment --all --timeout=8m
kubectl -n outdry port-forward svc/frontend 8080:80
```

```mermaid
flowchart LR
    ingress[Ingress] --> fsvc

    subgraph ns[Namespace: outdry]
        fsvc["frontend<br/>2 nginx pods"] -->|/api| bsvc["backend<br/>1-4 pods, HPA"]
        bsvc --> pg[("postgres<br/>StatefulSet, 1 Gi volume")]
        cfg[/"ConfigMap and Secret"/] -.-> bsvc
    end

    bsvc --> azure[(Azure Blob Storage)]
    bsvc --> smtp[/SMTP server/]
```

- Containers of the application run as non-root users with all Linux capabilities dropped.
- The backend's startup, liveness and readiness probes use Spring Boot Actuator.
- PostgreSQL is a single instance meant for a demo cluster. Use a managed database in production.
- The autoscaler needs [metrics-server](https://github.com/kubernetes-sigs/metrics-server).

## Development

```bash
# Backend: JDK 21, Maven and PostgreSQL (docker compose up -d postgres)
cd backend
export DB_PASSWORD=... JWT_SECRET_KEY=$(openssl rand -base64 48)
mvn spring-boot:run

# Frontend: Node 22, in another terminal. Vite forwards /api to localhost:8080
cd frontend
npm ci
npm run dev
```

`mvn verify` runs the backend tests and needs the same database and variables. All settings are listed in [`application.yml`](backend/src/main/resources/application.yml).

## Known limitations

- Links in the activation and recovery emails still point to `localhost:3000`, and the frontend has no page that handles them yet. Accounts can be activated through `POST /api/auth/activate-account?emailToken=...`.

## License

[MIT](backend/LICENSE)
