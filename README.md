# Stryde shoe store

A full-stack shoe store: a storefront, an admin panel with a counter till (POS), and separate workspaces for sales and support.
The browser app is written in TypeScript with React, the API in Python with Django.

<a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Home page, desktop" width="640"></a>
<a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Home page, phone" width="184"></a>

<a href="screenshots/desktop/brand-nike.webp"><img src="screenshots/desktop/brand-nike.webp" alt="Nike page, desktop" width="412"></a>
<a href="screenshots/desktop/admin-dashboard.webp"><img src="screenshots/desktop/admin-dashboard.webp" alt="Admin dashboard, desktop" width="412"></a>

All pictures here come from a demo store with invented people and orders.

> This repository holds the documentation and pictures of Stryde, not its source code. The commands and file names below belong to the project itself.

**Contents:** [Start](#start) · [Features](#features) · [Technology](#technology) · [Architecture](#architecture) · [Database](#database) · [Roles](#roles) · [Workflows](#workflows) · [API](#api) · [Settings](#settings) · [Tests](#tests) · [Deploy](#deploy) · [Security](#security) · [Screen sizes](#screen-sizes) · [Screenshots](#screenshots) · [Limits](#limits) · [Copyright](#copyright)

## Start

You need [Node.js](https://nodejs.org) 22.12 or newer and [Python](https://www.python.org) 3.12.

```bash
npm install
npm run setup          # virtualenv, .env, database, starter shoes
npm run create-admin   # your own admin login
npm run dev            # http://localhost:3300
```

| Page | URL |
| --- | --- |
| Store | http://localhost:3300 |
| Admin panel | http://localhost:3300/admin |
| Sales workspace | http://localhost:3300/sales |
| Support workspace | http://localhost:3300/support |
| Django admin | http://localhost:3300/django-admin/ |
| API directly from Django | http://127.0.0.1:8800/api/store/products/ |

| Command | What it does |
| --- | --- |
| `npm run dev` | Runs React with live reload and Django together |
| `npm run build` | Checks the types and builds the browser app into `dist/` |
| `npm start` | Serves the built app and Django |
| `npm run typecheck` | Checks the TypeScript types |
| `npm test` | Frontend tests |
| `npm run test:api` | Backend tests |

## Features

**Store**
- Home page whose colours follow the shoe you click
- One page per brand, with its own colours and animation, and Men, Women and Kids filters
- Product pages with several colours; each colour has its own photos, price, sizes and stock
- Search by several words ("red nike"), filters, sorting and a wishlist
- Cart, cash-on-delivery checkout, delivery time by PIN code
- Order tracking for customers and for guests
- Live chat with a sales person, and a contact form

**Admin**
- Dashboard with sales, stock and visitor graphs, each with a table view
- Counter sales (POS) with cash, UPI or card, discount, change, printed bill and refund
- Website orders, step by step, with courier and tracking number
- Stock levels, out-of-stock list and a history of every change
- Products: add, edit, delete, show or hide, and mark as popular, new arrival or latest
- Customers, and the pages each person opened with the time spent
- Chats, queries, newsletter, brands, hero shoes, sports, delivery times, page texts, bill details and team accounts

## Technology

**Languages:** TypeScript, Python, CSS, HTML, SQL (through the Django ORM), JavaScript (setup scripts).

| Part | Technology | Used for |
| --- | --- | --- |
| Frontend | React 19 | User interface |
| | TypeScript 5.9 | Typed code |
| | Vite 7 | Development server and build |
| | Tailwind CSS 4 | Styling |
| | React Router 7 | Pages and addresses |
| | TanStack Query 5 | Loading, caching and refreshing API data |
| | Axios | API requests and sign-in renewal |
| | Lucide, Sonner | Icons, pop-up messages |
| Web server | Node.js, Express 5, http-proxy-middleware | One address for the app, the API and the images |
| Deployment | Docker, GitHub Actions, Gunicorn | Tests, images and updates on the server |
| Backend | Python 3.12, Django 5.2 | Data models, rules, Django admin |
| | Django REST Framework | REST API, permissions, request limits |
| | Simple JWT | Sign-in tokens |
| | Pillow | Checking uploaded images |
| Database | SQLite, or PostgreSQL through psycopg | SQLite needs no setup; PostgreSQL is chosen in `.env` |
| Tests | Vitest, Django test runner | Frontend and backend tests |

The graphs are drawn with SVG and HTML in `src/admin/charts.tsx`, without a chart library.

## Architecture

The browser talks to one address only. Express serves the React app and passes API and image requests to Django.

```mermaid
flowchart LR
    B["Browser<br>React app"] -->|"port 3300"| E["Express<br>server.ts"]
    E -->|"pages, scripts, styles"| V["Vite (dev)<br>or dist/ (built)"]
    E -->|"/api, /media, /django-admin"| D["Django REST<br>port 8800"]
    D --> DB[("SQLite or<br>PostgreSQL")]
    D --> M["Uploaded images<br>backend/media"]
    D -.->|"only if set up"| S["Mail server"]
```

Inside the project, each area has its own Django app and its own frontend folder.

```text
server.ts               Starts Django, serves the app, proxies the API
scripts/                Setup and manage.py helpers
src/
  api/                  Axios client and one function per API call
  frontend/             Store pages and their components
  admin/                Admin pages, graphs, tables
  chat/                 Chat window, sales and support workspaces
  login/                Sign in and create account
  components/           Parts shared by several areas
  context/              The signed-in user
  hooks/                Store data and page tracking
  stores/               Cart, wishlist and guest orders kept in the browser
  lib/                  Types, prices, search, roles, till sums (with tests)
backend/
  shoes_backend/        Settings and main URLs
  account/              Users, roles, sign-in, permissions
  company/              Store name, contact details, GST, social links
  efrontend/            Shoes, orders, stock and the public store API
  eadmin/               Admin API: products, bills, stock, reports
  chatapp/              Chats and contact queries
  activity/             Page visits
  seed_media/           Photos of the starter shoes
docs/screenshots/       The pictures in this file
.github/workflows/      Tests, images and deploy on GitHub
Dockerfile, backend/Dockerfile, docker-compose.deploy.yml
```

Rules the code follows:
- Public and admin data use separate serializers, so private fields do not reach the store.
- Prices, totals and stock always come from the database, never from the browser.
- `place_order` is the only way to sell, online or at the counter. Every stock change goes through `move_stock`, which writes the history.
- An order copies the shoe's name, photo and price, so old bills stay correct after a product changes.

## Database

```mermaid
erDiagram
    MyUser ||--o{ Order : places
    MyUser ||--o| Conversation : "chats in"
    MyUser ||--o{ PageVisit : opens
    MyUser ||--o{ CustomerQuery : sends
    Category ||--o{ Product : groups
    Brand ||--o{ Product : makes
    ProductFamily ||--|{ Product : "has colours"
    Product ||--o{ ProductSize : "has sizes"
    Product ||--o{ HeroSlide : "shown in"
    Product |o--o{ OrderItem : "sold as"
    Product |o--o{ StockMove : "changes in"
    Order ||--|{ OrderItem : contains
    Order ||--|{ OrderEvent : "goes through"
    Order |o--o{ StockMove : causes
    Conversation ||--o{ ChatMessage : contains
    CustomerQuery ||--o{ QueryReply : "answered by"
```

| App | Tables |
| --- | --- |
| account | MyUser, LoginAttempt |
| company | Company |
| efrontend | Category, Brand, ProductFamily, Product, ProductSize, HeroSlide, Order, OrderItem, OrderEvent, StockMove, HomePageContent, DeliveryZone, Subscriber |
| chatapp | Conversation, ChatMessage, CustomerQuery, QueryReply |
| activity | PageVisit |

A `Product` is one colour of a shoe. Colours of the same shoe share a `ProductFamily`.

## Roles

| Role | Lands on | Can do |
| --- | --- | --- |
| Super admin | `/admin` | Everything, including creating admins |
| Company admin (Manager) | `/admin` | The whole admin panel, and team accounts except admins |
| Staff | `/admin` | The admin panel without Users |
| Sales person | `/sales` | Chat with the customers assigned to them |
| Support | `/support` | Answer messages from the contact page |
| Customer | `/` | Shop, track orders, chat |
| Guest | `/` | Shop, track an order by number and email, use the contact form |

Create team accounts in Admin > Team & users.

## Workflows

### Website order

```mermaid
sequenceDiagram
    actor C as Customer
    participant W as Store
    participant A as Django API
    participant D as Database
    actor T as Admin
    C->>W: Picks colour and size, checks out
    W->>A: POST /api/store/orders/create/
    A->>D: Locks the sizes, checks price and stock
    A->>D: Saves order and bill, lowers stock, writes history
    A-->>W: Order number and tracking page
    T->>A: Confirms, ships, delivers
    A->>D: Saves each step with its time
    C->>W: Follows the steps on the order page
```

If a pair has sold out in the meantime, nothing is saved and the customer sees which shoe is missing.

### Order steps

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed
    Confirmed --> Shipped
    Shipped --> Delivered
    Pending --> Cancelled
    Confirmed --> Cancelled
    Shipped --> Cancelled
    Delivered --> [*]
    Cancelled --> [*]
```

Steps cannot be skipped. Cancelling puts the pairs back in stock.

### Counter sale and refund

1. In Admin > New sale, pick the shoes and sizes, then the payment type and any discount.
2. The sale is saved as paid, stock goes down and the bill can be printed. Sending the same sale twice creates one bill only.
3. A refund, from the bill's page, cancels the whole bill and puts the pairs back.

GST is already part of the prices: `GST = total × rate ÷ (100 + rate)`.

### Stock

1. Each size of each colour has its own count. Three pairs or fewer counts as low.
2. Website orders, counter sales, cancellations, deliveries, damage and recounts all change it.
3. Admin > Stock history shows each change with its reason, person and order.

### Adding a shoe

1. Admin > Add product: name, brand and sport. A new brand or sport can be added there.
2. Add one or more colours, each with photos, price, sizes and stock.
3. Save. An active shoe is in the store at once, and a new brand gets its own page and menu entry.

### Chat

1. A signed-in customer writes from the chat button or a product page.
2. The first message goes to the active sales person with the fewest open chats. With no sales team, it waits in Admin > Chats.
3. The sales person answers in `/sales`. Open chats refresh every 3 seconds.
4. Admins see every chat and can hand it to someone else. If a sales person is switched off, their chats move to the rest of the team.

### Contact query

A message from `/contact` appears in `/support` and Admin > Queries as New. A reply marks it Answered. Replies are emailed only when a mail server is set up; until then, use "Open in email".

### Page activity

The browser reports the open page and how long it was in front, about every 20 seconds. Admin > Activity shows this by person and by page. The team is not tracked, no IP address is stored with visits, and visits are kept for 90 days. The store explains this on `/privacy`.

### Sign-in

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Django API
    B->>A: POST /api/account/login/
    A-->>B: Two httpOnly cookies: access (30 min), refresh (1 day)
    B->>A: Request after the access cookie ran out
    A-->>B: 401
    B->>A: POST /api/account/token/refresh/
    A-->>B: New access cookie
    B->>A: Same request again
    A-->>B: Data
```

Page scripts cannot read the cookies. Signing out cancels the refresh token.

## API

Every address starts with `http://localhost:3300`. Data is sent and received as JSON, except uploads.

### Account: `/api/account/`

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| POST | `login/` | Everyone | Sign in |
| POST | `register/` | Everyone | Create a customer account |
| GET | `check/` | Everyone | Who is signed in |
| POST | `token/refresh/` | Refresh cookie | Renew the sign-in |
| POST | `logout/` | Everyone | Sign out |
| GET, PATCH | `profile/` | Signed in | Own details |

### Store: `/api/store/`

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `categories/` | Everyone | Sports |
| GET | `brands/` | Everyone | Brands and their colours |
| GET | `products/` | Everyone | Shoes, with filters |
| GET | `products/<slug>/` | Everyone | One shoe |
| GET | `products/<slug>/related/` | Everyone | Similar shoes |
| GET | `delivery/?pin=411001` | Everyone | Delivery days for a PIN code |
| GET | `hero-slides/` | Everyone | Home page shoes |
| GET | `home-content/` | Everyone | Page texts |
| POST | `orders/create/` | Everyone | Place an order |
| POST | `orders/lookup/` | Everyone | Find an order by number and email |
| GET | `orders/my-orders/` | Signed in | Own orders |
| GET | `orders/track/<uuid>/` | Anyone with the link | Order progress |
| POST | `subscribe/` | Everyone | Join the newsletter |

### Admin: `/api/admin/`

Access: super admin, company admin and staff. `users/` is for super admins and company admins only.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `dashboard/stats/?days=30` | Numbers and graphs |
| GET, POST | `categories/`, `brands/`, `hero-slides/`, `delivery-zones/` | List, add |
| GET, PATCH, DELETE | `categories/<id>/`, `brands/<id>/`, `hero-slides/<id>/`, `delivery-zones/<id>/` | Read, change, delete |
| POST | `shoes/` | Add a shoe with its colours and sizes |
| GET, PUT | `shoes/<id>/` | Read or change a shoe with its colours and sizes |
| GET | `products/` | Every colour in the store |
| PATCH, DELETE | `products/<id>/` | Switches for one colour, or delete it |
| GET | `orders/`, `orders/<id>/`, `orders/counts/` | Website orders |
| PATCH | `orders/<id>/` | Next step, courier, tracking number |
| GET | `pos/products/` | Shoes for the till |
| GET, POST | `bills/` | List bills, make a counter sale |
| GET | `bills/<id>/` | One bill |
| POST | `bills/<id>/refund/` | Refund a counter sale |
| GET | `stock/`, `stock/history/` | Stock levels, all changes |
| POST | `stock/<id>/move/` | Change the stock of one size |
| GET | `customers/` | Customers with orders and spending |
| GET, POST | `users/` | List or add people |
| PATCH | `users/<id>/` | Role, active or not |
| GET | `subscribers/` | Newsletter list |
| DELETE | `subscribers/<id>/` | Remove an address |
| GET, PUT | `home-content/` | Page texts |
| POST | `upload/` | PNG, JPG or WebP image up to 5 MB |

### Chat: `/api/chat/`

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET, POST | `me/` | Customer | Read own chat, write a message |
| POST | `me/read/` | Customer | Mark as read |
| POST | `contact/` | Everyone | Send a contact query |
| GET | `waiting/` | Team | Number of new messages |
| GET | `conversations/` | Admin, sales | Chats |
| PATCH | `conversations/<id>/` | Admin, sales | Close or reopen; admins can hand over |
| GET, POST | `conversations/<id>/messages/` | Admin, sales | Read, reply |
| POST | `conversations/<id>/read/` | Admin, sales | Mark as read |
| GET | `queries/` | Admin, support | Contact queries |
| PATCH, DELETE | `queries/<id>/` | Admin, support | Change status; only admins delete |
| POST | `queries/<id>/replies/` | Admin, support | Reply |

### Activity and company

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/api/activity/visit/` | Everyone | Report a page visit |
| GET | `/api/activity/people/` | Admin | Visitors and time spent |
| GET | `/api/activity/people/<key>/` | Admin | One person's pages |
| GET | `/api/activity/pages/` | Admin | Visits per page |
| GET | `/api/companies/current/` | Everyone | Store details |
| PATCH | `/api/companies/current/` | Admin | Change store details |

### Request limits

| Request | Limit per visitor |
| --- | --- |
| Sign in, create account | 10 a minute |
| Orders, contact form, newsletter | 20 an hour |
| Order lookup | 20 an hour |
| Chat messages | 30 a minute |
| Image uploads | 300 an hour |
| Page visits | 240 a minute |

## Settings

`npm run setup` copies `backend/.env.example` to `backend/.env` and puts a random secret key in it. Keep `.env` private.

| Setting | Meaning |
| --- | --- |
| `SECRET_KEY` | Signs sessions and tokens |
| `DEBUG` | `True` for development, `False` when public |
| `ALLOWED_HOSTS` | Domain names of the store, with commas |
| `COOKIE_SECURE` | `True` when the store runs on HTTPS |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` | PostgreSQL; an empty `POSTGRES_DB` means SQLite |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `DEFAULT_FROM_EMAIL` | Mail server for replies to queries |

`PORT` (3300), `API_PORT` (8800) and `HOST` (127.0.0.1) can be set as environment variables when starting the server. With `API_URL`, Express uses a Django server that is already running.

## Tests

```bash
npm run typecheck
npm test            # 19 frontend tests
npm run test:api    # 62 API tests
```

The backend tests cover permissions, ordering, stock, bills, refunds, chat, queries and activity. The frontend tests cover search, prices, colours, roles, the cart and the till.

## Deploy

`.github/workflows/docker.yml` runs on every push to `main`:

```mermaid
flowchart LR
    P["Push to main"] --> T["Types and tests"]
    T --> F["Frontend image"]
    T --> K["Backend image"]
    F --> G[("GitHub Container<br>Registry")]
    K --> G
    G --> D["Server, over SSH<br>docker compose"]
```

A pull request runs the tests and builds the images, but publishes and deploys nothing. Without the SSH secrets, the deploy is skipped.

The server needs Docker with Compose. In GitHub, open Settings > Secrets and variables > Actions.

| Secret | Meaning |
| --- | --- |
| `SSH_HOST`, `SSH_USER`, `SSH_PASSWORD` | Server login |
| `SSH_PORT` | Optional, 22 if empty |
| `DJANGO_SECRET_KEY` | Optional. If empty, the server makes its own key and keeps it with the database |
| `DJANGO_SUPERUSER_EMAIL`, `DJANGO_SUPERUSER_PASSWORD`, `DJANGO_SUPERUSER_NAME` | Admin login, set at every deploy: a new account is created, and an existing account with this email becomes super admin with this password |

| Variable | Default | Meaning |
| --- | --- | --- |
| `WEB_PORT` | 6200 | Port of the store on the server |
| `API_PORT` | 8200 | Port of the backend on the server |
| `SITE_HOSTS` | `SSH_HOST` | Addresses of the store, with commas and without `https://` |
| `COOKIE_SECURE` | False | Set to `True` once the store runs on HTTPS |
| `NUM_PROXIES` | 1 | Set to 2 with nginx or a similar proxy in front, so request limits count each visitor |

The files are in the folder `~/stryde` on the server.

The store opens on `WEB_PORT`, with the admin panel at `/admin`. The backend opens on `API_PORT`, with Django admin at `/django-admin/`.

The SQLite database and uploaded images are kept in the Docker volume `stryde_data`; back it up. The starter shoes are added on the first start only.

## Security

How the store protects its data:
- Passwords are stored as hashes. Sign-in tokens are in httpOnly cookies, which page scripts cannot read.
- The API checks the person's role on every private request, not only in the browser.
- Prices, totals and stock come from the database, so a changed request cannot lower a price.
- Sign-in, orders, forms, chat and uploads have [request limits](#request-limits).
- Uploads must be real PNG, JPG or WebP images up to 5 MB, and get a new file name.

Before opening a store to customers:
- Put HTTPS in front of it and set `COOKIE_SECURE` to `True`. Plain `http://` does not protect passwords.
- Use a long, unique admin password, and an SSH key instead of a password on the server.
- Back up the database and uploaded images.

Never commit `backend/.env`, a database, customer data or passwords. The `.gitignore` leaves these files out. Server logins belong in GitHub Secrets.

Found a security problem? Please report it privately to the owner, not in a public issue.

## Screen sizes

The pages were checked in Chrome at widths of 320, 375, 600, 768, 1024, 1366 and 1920 pixels.

| Screen | Store | Admin |
| --- | --- | --- |
| Phone, under 640 px | Two shoes per row, slide-out menu, swipe photos | Menu button, each table row becomes a card |
| Tablet, 640 to 1023 px | Three shoes per row, slide-out menu | Menu button, wide tables scroll sideways |
| Laptop and larger | Full menu, up to four shoes per row | Fixed side menu, full tables |

## Screenshots

Select a picture to open it in full size. Sizes: desktop 1440 px, tablet 820 px, phone 390 px.

### Store

| Page | Desktop | Tablet | Phone |
| --- | --- | --- | --- |
| **Home**<br>`/` | <a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Home, desktop" width="460"></a> | <a href="screenshots/tablet/home.webp"><img src="screenshots/tablet/home.webp" alt="Home, tablet" width="210"></a> | <a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Home, phone" width="130"></a> |
| **Brands menu** | <a href="screenshots/desktop/menu-brands.webp"><img src="screenshots/desktop/menu-brands.webp" alt="Brands menu, desktop" width="460"></a> |  |  |
| **Search** | <a href="screenshots/desktop/search-panel.webp"><img src="screenshots/desktop/search-panel.webp" alt="Search, desktop" width="460"></a> | <a href="screenshots/tablet/search-panel.webp"><img src="screenshots/tablet/search-panel.webp" alt="Search, tablet" width="210"></a> | <a href="screenshots/phone/search-panel.webp"><img src="screenshots/phone/search-panel.webp" alt="Search, phone" width="130"></a> |
| **All shoes**<br>`/shop` | <a href="screenshots/desktop/shop.webp"><img src="screenshots/desktop/shop.webp" alt="All shoes, desktop" width="460"></a> | <a href="screenshots/tablet/shop.webp"><img src="screenshots/tablet/shop.webp" alt="All shoes, tablet" width="210"></a> | <a href="screenshots/phone/shop.webp"><img src="screenshots/phone/shop.webp" alt="All shoes, phone" width="130"></a> |
| **Search results**<br>`/shop?search=nike` | <a href="screenshots/desktop/shop-search.webp"><img src="screenshots/desktop/shop-search.webp" alt="Search results, desktop" width="460"></a> | <a href="screenshots/tablet/shop-search.webp"><img src="screenshots/tablet/shop-search.webp" alt="Search results, tablet" width="210"></a> | <a href="screenshots/phone/shop-search.webp"><img src="screenshots/phone/shop-search.webp" alt="Search results, phone" width="130"></a> |
| **Product**<br>`/product/nike-air-max-270` | <a href="screenshots/desktop/product.webp"><img src="screenshots/desktop/product.webp" alt="Product, desktop" width="460"></a> | <a href="screenshots/tablet/product.webp"><img src="screenshots/tablet/product.webp" alt="Product, tablet" width="210"></a> | <a href="screenshots/phone/product.webp"><img src="screenshots/phone/product.webp" alt="Product, phone" width="130"></a> |
| **Product with several colours**<br>`/product/aura-01` | <a href="screenshots/desktop/product-colours.webp"><img src="screenshots/desktop/product-colours.webp" alt="Product with several colours, desktop" width="460"></a> | <a href="screenshots/tablet/product-colours.webp"><img src="screenshots/tablet/product-colours.webp" alt="Product with several colours, tablet" width="210"></a> | <a href="screenshots/phone/product-colours.webp"><img src="screenshots/phone/product-colours.webp" alt="Product with several colours, phone" width="130"></a> |
| **Nike**<br>`/brand/nike` | <a href="screenshots/desktop/brand-nike.webp"><img src="screenshots/desktop/brand-nike.webp" alt="Nike, desktop" width="460"></a> | <a href="screenshots/tablet/brand-nike.webp"><img src="screenshots/tablet/brand-nike.webp" alt="Nike, tablet" width="210"></a> | <a href="screenshots/phone/brand-nike.webp"><img src="screenshots/phone/brand-nike.webp" alt="Nike, phone" width="130"></a> |
| **Adidas**<br>`/brand/adidas` | <a href="screenshots/desktop/brand-adidas.webp"><img src="screenshots/desktop/brand-adidas.webp" alt="Adidas, desktop" width="460"></a> | <a href="screenshots/tablet/brand-adidas.webp"><img src="screenshots/tablet/brand-adidas.webp" alt="Adidas, tablet" width="210"></a> | <a href="screenshots/phone/brand-adidas.webp"><img src="screenshots/phone/brand-adidas.webp" alt="Adidas, phone" width="130"></a> |
| **Jordan**<br>`/brand/jordan` | <a href="screenshots/desktop/brand-jordan.webp"><img src="screenshots/desktop/brand-jordan.webp" alt="Jordan, desktop" width="460"></a> | <a href="screenshots/tablet/brand-jordan.webp"><img src="screenshots/tablet/brand-jordan.webp" alt="Jordan, tablet" width="210"></a> | <a href="screenshots/phone/brand-jordan.webp"><img src="screenshots/phone/brand-jordan.webp" alt="Jordan, phone" width="130"></a> |
| **New Balance**<br>`/brand/new-balance` | <a href="screenshots/desktop/brand-new-balance.webp"><img src="screenshots/desktop/brand-new-balance.webp" alt="New Balance, desktop" width="460"></a> | <a href="screenshots/tablet/brand-new-balance.webp"><img src="screenshots/tablet/brand-new-balance.webp" alt="New Balance, tablet" width="210"></a> | <a href="screenshots/phone/brand-new-balance.webp"><img src="screenshots/phone/brand-new-balance.webp" alt="New Balance, phone" width="130"></a> |
| **Aura**<br>`/brand/aura` | <a href="screenshots/desktop/brand-aura.webp"><img src="screenshots/desktop/brand-aura.webp" alt="Aura, desktop" width="460"></a> | <a href="screenshots/tablet/brand-aura.webp"><img src="screenshots/tablet/brand-aura.webp" alt="Aura, tablet" width="210"></a> | <a href="screenshots/phone/brand-aura.webp"><img src="screenshots/phone/brand-aura.webp" alt="Aura, phone" width="130"></a> |
| **Cart** | <a href="screenshots/desktop/cart.webp"><img src="screenshots/desktop/cart.webp" alt="Cart, desktop" width="460"></a> | <a href="screenshots/tablet/cart.webp"><img src="screenshots/tablet/cart.webp" alt="Cart, tablet" width="210"></a> | <a href="screenshots/phone/cart.webp"><img src="screenshots/phone/cart.webp" alt="Cart, phone" width="130"></a> |
| **Checkout**<br>`/checkout` | <a href="screenshots/desktop/checkout.webp"><img src="screenshots/desktop/checkout.webp" alt="Checkout, desktop" width="460"></a> | <a href="screenshots/tablet/checkout.webp"><img src="screenshots/tablet/checkout.webp" alt="Checkout, tablet" width="210"></a> | <a href="screenshots/phone/checkout.webp"><img src="screenshots/phone/checkout.webp" alt="Checkout, phone" width="130"></a> |
| **Order progress**<br>`/order/:id` | <a href="screenshots/desktop/order.webp"><img src="screenshots/desktop/order.webp" alt="Order progress, desktop" width="460"></a> | <a href="screenshots/tablet/order.webp"><img src="screenshots/tablet/order.webp" alt="Order progress, tablet" width="210"></a> | <a href="screenshots/phone/order.webp"><img src="screenshots/phone/order.webp" alt="Order progress, phone" width="130"></a> |
| **Track order**<br>`/track` | <a href="screenshots/desktop/track.webp"><img src="screenshots/desktop/track.webp" alt="Track order, desktop" width="460"></a> | <a href="screenshots/tablet/track.webp"><img src="screenshots/tablet/track.webp" alt="Track order, tablet" width="210"></a> | <a href="screenshots/phone/track.webp"><img src="screenshots/phone/track.webp" alt="Track order, phone" width="130"></a> |
| **My account**<br>`/account` | <a href="screenshots/desktop/account.webp"><img src="screenshots/desktop/account.webp" alt="My account, desktop" width="460"></a> | <a href="screenshots/tablet/account.webp"><img src="screenshots/tablet/account.webp" alt="My account, tablet" width="210"></a> | <a href="screenshots/phone/account.webp"><img src="screenshots/phone/account.webp" alt="My account, phone" width="130"></a> |
| **Wishlist**<br>`/wishlist` | <a href="screenshots/desktop/wishlist.webp"><img src="screenshots/desktop/wishlist.webp" alt="Wishlist, desktop" width="460"></a> | <a href="screenshots/tablet/wishlist.webp"><img src="screenshots/tablet/wishlist.webp" alt="Wishlist, tablet" width="210"></a> | <a href="screenshots/phone/wishlist.webp"><img src="screenshots/phone/wishlist.webp" alt="Wishlist, phone" width="130"></a> |
| **Customer chat** | <a href="screenshots/desktop/chat.webp"><img src="screenshots/desktop/chat.webp" alt="Customer chat, desktop" width="460"></a> | <a href="screenshots/tablet/chat.webp"><img src="screenshots/tablet/chat.webp" alt="Customer chat, tablet" width="210"></a> | <a href="screenshots/phone/chat.webp"><img src="screenshots/phone/chat.webp" alt="Customer chat, phone" width="130"></a> |
| **Contact**<br>`/contact` | <a href="screenshots/desktop/contact.webp"><img src="screenshots/desktop/contact.webp" alt="Contact, desktop" width="460"></a> | <a href="screenshots/tablet/contact.webp"><img src="screenshots/tablet/contact.webp" alt="Contact, tablet" width="210"></a> | <a href="screenshots/phone/contact.webp"><img src="screenshots/phone/contact.webp" alt="Contact, phone" width="130"></a> |
| **Sign in**<br>`/signin` | <a href="screenshots/desktop/sign-in.webp"><img src="screenshots/desktop/sign-in.webp" alt="Sign in, desktop" width="460"></a> | <a href="screenshots/tablet/sign-in.webp"><img src="screenshots/tablet/sign-in.webp" alt="Sign in, tablet" width="210"></a> | <a href="screenshots/phone/sign-in.webp"><img src="screenshots/phone/sign-in.webp" alt="Sign in, phone" width="130"></a> |
| **Create account**<br>`/signup` | <a href="screenshots/desktop/sign-up.webp"><img src="screenshots/desktop/sign-up.webp" alt="Create account, desktop" width="460"></a> | <a href="screenshots/tablet/sign-up.webp"><img src="screenshots/tablet/sign-up.webp" alt="Create account, tablet" width="210"></a> | <a href="screenshots/phone/sign-up.webp"><img src="screenshots/phone/sign-up.webp" alt="Create account, phone" width="130"></a> |
| **Privacy**<br>`/privacy` | <a href="screenshots/desktop/privacy.webp"><img src="screenshots/desktop/privacy.webp" alt="Privacy, desktop" width="460"></a> | <a href="screenshots/tablet/privacy.webp"><img src="screenshots/tablet/privacy.webp" alt="Privacy, tablet" width="210"></a> | <a href="screenshots/phone/privacy.webp"><img src="screenshots/phone/privacy.webp" alt="Privacy, phone" width="130"></a> |
| **Page not found** | <a href="screenshots/desktop/not-found.webp"><img src="screenshots/desktop/not-found.webp" alt="Page not found, desktop" width="460"></a> | <a href="screenshots/tablet/not-found.webp"><img src="screenshots/tablet/not-found.webp" alt="Page not found, tablet" width="210"></a> | <a href="screenshots/phone/not-found.webp"><img src="screenshots/phone/not-found.webp" alt="Page not found, phone" width="130"></a> |

### Admin panel

| Page | Desktop | Tablet | Phone |
| --- | --- | --- | --- |
| **Admin sign in**<br>`/admin` | <a href="screenshots/desktop/admin-sign-in.webp"><img src="screenshots/desktop/admin-sign-in.webp" alt="Admin sign in, desktop" width="460"></a> | <a href="screenshots/tablet/admin-sign-in.webp"><img src="screenshots/tablet/admin-sign-in.webp" alt="Admin sign in, tablet" width="210"></a> | <a href="screenshots/phone/admin-sign-in.webp"><img src="screenshots/phone/admin-sign-in.webp" alt="Admin sign in, phone" width="130"></a> |
| **Dashboard**<br>`/admin` | <a href="screenshots/desktop/admin-dashboard.webp"><img src="screenshots/desktop/admin-dashboard.webp" alt="Dashboard, desktop" width="460"></a> | <a href="screenshots/tablet/admin-dashboard.webp"><img src="screenshots/tablet/admin-dashboard.webp" alt="Dashboard, tablet" width="210"></a> | <a href="screenshots/phone/admin-dashboard.webp"><img src="screenshots/phone/admin-dashboard.webp" alt="Dashboard, phone" width="130"></a> |
| **New sale (POS)**<br>`/admin/pos` | <a href="screenshots/desktop/admin-new-sale.webp"><img src="screenshots/desktop/admin-new-sale.webp" alt="New sale (POS), desktop" width="460"></a> | <a href="screenshots/tablet/admin-new-sale.webp"><img src="screenshots/tablet/admin-new-sale.webp" alt="New sale (POS), tablet" width="210"></a> | <a href="screenshots/phone/admin-new-sale.webp"><img src="screenshots/phone/admin-new-sale.webp" alt="New sale (POS), phone" width="130"></a> |
| **Website orders**<br>`/admin/orders` | <a href="screenshots/desktop/admin-orders.webp"><img src="screenshots/desktop/admin-orders.webp" alt="Website orders, desktop" width="460"></a> | <a href="screenshots/tablet/admin-orders.webp"><img src="screenshots/tablet/admin-orders.webp" alt="Website orders, tablet" width="210"></a> | <a href="screenshots/phone/admin-orders.webp"><img src="screenshots/phone/admin-orders.webp" alt="Website orders, phone" width="130"></a> |
| **Bills**<br>`/admin/bills` | <a href="screenshots/desktop/admin-bills.webp"><img src="screenshots/desktop/admin-bills.webp" alt="Bills, desktop" width="460"></a> | <a href="screenshots/tablet/admin-bills.webp"><img src="screenshots/tablet/admin-bills.webp" alt="Bills, tablet" width="210"></a> | <a href="screenshots/phone/admin-bills.webp"><img src="screenshots/phone/admin-bills.webp" alt="Bills, phone" width="130"></a> |
| **One bill**<br>`/admin/bills/:id` | <a href="screenshots/desktop/admin-bill.webp"><img src="screenshots/desktop/admin-bill.webp" alt="One bill, desktop" width="460"></a> | <a href="screenshots/tablet/admin-bill.webp"><img src="screenshots/tablet/admin-bill.webp" alt="One bill, tablet" width="210"></a> | <a href="screenshots/phone/admin-bill.webp"><img src="screenshots/phone/admin-bill.webp" alt="One bill, phone" width="130"></a> |
| **Stock**<br>`/admin/stock` | <a href="screenshots/desktop/admin-stock.webp"><img src="screenshots/desktop/admin-stock.webp" alt="Stock, desktop" width="460"></a> | <a href="screenshots/tablet/admin-stock.webp"><img src="screenshots/tablet/admin-stock.webp" alt="Stock, tablet" width="210"></a> | <a href="screenshots/phone/admin-stock.webp"><img src="screenshots/phone/admin-stock.webp" alt="Stock, phone" width="130"></a> |
| **Out of stock**<br>`/admin/stock?show=out` | <a href="screenshots/desktop/admin-out-of-stock.webp"><img src="screenshots/desktop/admin-out-of-stock.webp" alt="Out of stock, desktop" width="460"></a> | <a href="screenshots/tablet/admin-out-of-stock.webp"><img src="screenshots/tablet/admin-out-of-stock.webp" alt="Out of stock, tablet" width="210"></a> | <a href="screenshots/phone/admin-out-of-stock.webp"><img src="screenshots/phone/admin-out-of-stock.webp" alt="Out of stock, phone" width="130"></a> |
| **Stock history**<br>`/admin/stock/history` | <a href="screenshots/desktop/admin-stock-history.webp"><img src="screenshots/desktop/admin-stock-history.webp" alt="Stock history, desktop" width="460"></a> | <a href="screenshots/tablet/admin-stock-history.webp"><img src="screenshots/tablet/admin-stock-history.webp" alt="Stock history, tablet" width="210"></a> | <a href="screenshots/phone/admin-stock-history.webp"><img src="screenshots/phone/admin-stock-history.webp" alt="Stock history, phone" width="130"></a> |
| **Products**<br>`/admin/products` | <a href="screenshots/desktop/admin-products.webp"><img src="screenshots/desktop/admin-products.webp" alt="Products, desktop" width="460"></a> | <a href="screenshots/tablet/admin-products.webp"><img src="screenshots/tablet/admin-products.webp" alt="Products, tablet" width="210"></a> | <a href="screenshots/phone/admin-products.webp"><img src="screenshots/phone/admin-products.webp" alt="Products, phone" width="130"></a> |
| **Add product**<br>`/admin/products/add` | <a href="screenshots/desktop/admin-add-product.webp"><img src="screenshots/desktop/admin-add-product.webp" alt="Add product, desktop" width="460"></a> | <a href="screenshots/tablet/admin-add-product.webp"><img src="screenshots/tablet/admin-add-product.webp" alt="Add product, tablet" width="210"></a> | <a href="screenshots/phone/admin-add-product.webp"><img src="screenshots/phone/admin-add-product.webp" alt="Add product, phone" width="130"></a> |
| **Edit product**<br>`/admin/products/:family` | <a href="screenshots/desktop/admin-edit-product.webp"><img src="screenshots/desktop/admin-edit-product.webp" alt="Edit product, desktop" width="460"></a> | <a href="screenshots/tablet/admin-edit-product.webp"><img src="screenshots/tablet/admin-edit-product.webp" alt="Edit product, tablet" width="210"></a> | <a href="screenshots/phone/admin-edit-product.webp"><img src="screenshots/phone/admin-edit-product.webp" alt="Edit product, phone" width="130"></a> |
| **Customers**<br>`/admin/customers` | <a href="screenshots/desktop/admin-customers.webp"><img src="screenshots/desktop/admin-customers.webp" alt="Customers, desktop" width="460"></a> | <a href="screenshots/tablet/admin-customers.webp"><img src="screenshots/tablet/admin-customers.webp" alt="Customers, tablet" width="210"></a> | <a href="screenshots/phone/admin-customers.webp"><img src="screenshots/phone/admin-customers.webp" alt="Customers, phone" width="130"></a> |
| **One customer**<br>`/admin/activity/:key` | <a href="screenshots/desktop/admin-customer.webp"><img src="screenshots/desktop/admin-customer.webp" alt="One customer, desktop" width="460"></a> | <a href="screenshots/tablet/admin-customer.webp"><img src="screenshots/tablet/admin-customer.webp" alt="One customer, tablet" width="210"></a> | <a href="screenshots/phone/admin-customer.webp"><img src="screenshots/phone/admin-customer.webp" alt="One customer, phone" width="130"></a> |
| **Activity**<br>`/admin/activity` | <a href="screenshots/desktop/admin-activity.webp"><img src="screenshots/desktop/admin-activity.webp" alt="Activity, desktop" width="460"></a> | <a href="screenshots/tablet/admin-activity.webp"><img src="screenshots/tablet/admin-activity.webp" alt="Activity, tablet" width="210"></a> | <a href="screenshots/phone/admin-activity.webp"><img src="screenshots/phone/admin-activity.webp" alt="Activity, phone" width="130"></a> |
| **Activity by page**<br>`/admin/activity?view=pages` | <a href="screenshots/desktop/admin-activity-pages.webp"><img src="screenshots/desktop/admin-activity-pages.webp" alt="Activity by page, desktop" width="460"></a> | <a href="screenshots/tablet/admin-activity-pages.webp"><img src="screenshots/tablet/admin-activity-pages.webp" alt="Activity by page, tablet" width="210"></a> | <a href="screenshots/phone/admin-activity-pages.webp"><img src="screenshots/phone/admin-activity-pages.webp" alt="Activity by page, phone" width="130"></a> |
| **Chats**<br>`/admin/chats` | <a href="screenshots/desktop/admin-chats.webp"><img src="screenshots/desktop/admin-chats.webp" alt="Chats, desktop" width="460"></a> | <a href="screenshots/tablet/admin-chats.webp"><img src="screenshots/tablet/admin-chats.webp" alt="Chats, tablet" width="210"></a> | <a href="screenshots/phone/admin-chats.webp"><img src="screenshots/phone/admin-chats.webp" alt="Chats, phone" width="130"></a> |
| **Queries**<br>`/admin/queries` | <a href="screenshots/desktop/admin-queries.webp"><img src="screenshots/desktop/admin-queries.webp" alt="Queries, desktop" width="460"></a> | <a href="screenshots/tablet/admin-queries.webp"><img src="screenshots/tablet/admin-queries.webp" alt="Queries, tablet" width="210"></a> | <a href="screenshots/phone/admin-queries.webp"><img src="screenshots/phone/admin-queries.webp" alt="Queries, phone" width="130"></a> |
| **Newsletter**<br>`/admin/newsletter` | <a href="screenshots/desktop/admin-newsletter.webp"><img src="screenshots/desktop/admin-newsletter.webp" alt="Newsletter, desktop" width="460"></a> | <a href="screenshots/tablet/admin-newsletter.webp"><img src="screenshots/tablet/admin-newsletter.webp" alt="Newsletter, tablet" width="210"></a> | <a href="screenshots/phone/admin-newsletter.webp"><img src="screenshots/phone/admin-newsletter.webp" alt="Newsletter, phone" width="130"></a> |
| **Brands**<br>`/admin/brands` | <a href="screenshots/desktop/admin-brands.webp"><img src="screenshots/desktop/admin-brands.webp" alt="Brands, desktop" width="460"></a> | <a href="screenshots/tablet/admin-brands.webp"><img src="screenshots/tablet/admin-brands.webp" alt="Brands, tablet" width="210"></a> | <a href="screenshots/phone/admin-brands.webp"><img src="screenshots/phone/admin-brands.webp" alt="Brands, phone" width="130"></a> |
| **Hero shoes**<br>`/admin/hero` | <a href="screenshots/desktop/admin-hero-shoes.webp"><img src="screenshots/desktop/admin-hero-shoes.webp" alt="Hero shoes, desktop" width="460"></a> | <a href="screenshots/tablet/admin-hero-shoes.webp"><img src="screenshots/tablet/admin-hero-shoes.webp" alt="Hero shoes, tablet" width="210"></a> | <a href="screenshots/phone/admin-hero-shoes.webp"><img src="screenshots/phone/admin-hero-shoes.webp" alt="Hero shoes, phone" width="130"></a> |
| **Sports and delivery**<br>`/admin/lists` | <a href="screenshots/desktop/admin-sports-delivery.webp"><img src="screenshots/desktop/admin-sports-delivery.webp" alt="Sports and delivery, desktop" width="460"></a> | <a href="screenshots/tablet/admin-sports-delivery.webp"><img src="screenshots/tablet/admin-sports-delivery.webp" alt="Sports and delivery, tablet" width="210"></a> | <a href="screenshots/phone/admin-sports-delivery.webp"><img src="screenshots/phone/admin-sports-delivery.webp" alt="Sports and delivery, phone" width="130"></a> |
| **Content and bill details**<br>`/admin/content` | <a href="screenshots/desktop/admin-content.webp"><img src="screenshots/desktop/admin-content.webp" alt="Content and bill details, desktop" width="460"></a> | <a href="screenshots/tablet/admin-content.webp"><img src="screenshots/tablet/admin-content.webp" alt="Content and bill details, tablet" width="210"></a> | <a href="screenshots/phone/admin-content.webp"><img src="screenshots/phone/admin-content.webp" alt="Content and bill details, phone" width="130"></a> |
| **Team and users**<br>`/admin/users` | <a href="screenshots/desktop/admin-users.webp"><img src="screenshots/desktop/admin-users.webp" alt="Team and users, desktop" width="460"></a> | <a href="screenshots/tablet/admin-users.webp"><img src="screenshots/tablet/admin-users.webp" alt="Team and users, tablet" width="210"></a> | <a href="screenshots/phone/admin-users.webp"><img src="screenshots/phone/admin-users.webp" alt="Team and users, phone" width="130"></a> |

### Sales and support

| Page | Desktop | Tablet | Phone |
| --- | --- | --- | --- |
| **Sales person**<br>`/sales` | <a href="screenshots/desktop/sales-chats.webp"><img src="screenshots/desktop/sales-chats.webp" alt="Sales person, desktop" width="460"></a> | <a href="screenshots/tablet/sales-chats.webp"><img src="screenshots/tablet/sales-chats.webp" alt="Sales person, tablet" width="210"></a> | <a href="screenshots/phone/sales-chats.webp"><img src="screenshots/phone/sales-chats.webp" alt="Sales person, phone" width="130"></a> |
| **Support**<br>`/support` | <a href="screenshots/desktop/support-queries.webp"><img src="screenshots/desktop/support-queries.webp" alt="Support, desktop" width="460"></a> | <a href="screenshots/tablet/support-queries.webp"><img src="screenshots/tablet/support-queries.webp" alt="Support, tablet" width="210"></a> | <a href="screenshots/phone/support-queries.webp"><img src="screenshots/phone/support-queries.webp" alt="Support, phone" width="130"></a> |

### Menus on small screens

| Page | Tablet | Phone |
| --- | --- | --- |
| **Store menu** | <a href="screenshots/tablet/menu.webp"><img src="screenshots/tablet/menu.webp" alt="Store menu, tablet" width="210"></a> | <a href="screenshots/phone/menu.webp"><img src="screenshots/phone/menu.webp" alt="Store menu, phone" width="130"></a> |
| **Admin menu** | <a href="screenshots/tablet/admin-menu.webp"><img src="screenshots/tablet/admin-menu.webp" alt="Admin menu, tablet" width="210"></a> | <a href="screenshots/phone/admin-menu.webp"><img src="screenshots/phone/admin-menu.webp" alt="Admin menu, phone" width="130"></a> |

## Limits

- Website orders are cash on delivery. The till records UPI and card payments but does not take them.
- There is no password reset, and no automatic email or SMS about orders.
- Refunds are for a whole bill, and each bill has one GST rate.
- `npm start` uses Django's development server. For a public store, use the Docker setup, which runs Gunicorn, and put HTTPS in front of it.
- Brand names and shoe photos belong to their owners. Check that you may use them before opening the store to the public.

## Copyright

Stryde has no open-source licence. Please ask the owner before you copy or reuse its design, texts or code.

Nike, Jordan, Adidas and New Balance are trademarks of their owners. This project is not connected to or approved by them.
