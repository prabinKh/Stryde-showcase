# Stryde

An online shoe store with its own admin panel, counter till and customer chat. It works on phones, tablets and computers.

<a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Stryde home page on a computer" width="640"></a>
<a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Stryde home page on a phone" width="184"></a>

This page shows what Stryde looks like and what it does. The source code is private. The people and orders in the pictures are invented.

**Contents:** [For shoppers](#for-shoppers) · [For the store team](#for-the-store-team) · [Who uses it](#who-uses-it) · [How it works](#how-it-works) · [Architecture](#architecture) · [Technology](#technology) · [Pictures](#pictures) · [Copyright](#copyright)

## For shoppers

- A home page that changes colour with the shoe you choose
- A page for each brand, with shoes for men, women and kids
- Several colours of one shoe, each with its own photos, price and sizes
- Search by brand, colour, sport or name
- Wishlist, cart and cash on delivery
- Delivery time by PIN code
- Order tracking, with or without an account
- Chat with a sales person

## For the store team

- Dashboard with graphs of sales, stock and visitors
- Counter till with cash, UPI or card, discounts, printed bills and refunds
- Website orders, from new to delivered
- Stock for every size, with a history of each change
- Products, brands, home page and texts that the team can change without a programmer
- Separate workspaces for sales and customer support

The till records UPI and card payments; the payment itself is taken on the store's own machine or app.

## Who uses it

| Person | What they do in Stryde |
| --- | --- |
| Guest | Shops, tracks an order, sends a question |
| Customer | Also sees all their orders and chats with a sales person |
| Sales person | Chats with the customers assigned to them |
| Support | Answers questions from the contact page |
| Staff | Runs the store: orders, till, stock and products |
| Manager and owner | Also manage the team's accounts |

Each person sees only the parts meant for their role.

## How it works

### Website order

```mermaid
flowchart LR
    A["Choose shoe<br>and size"] --> B["Check out"] --> C["Store<br>confirms"] --> D["Shipped"] --> E["Delivered<br>and paid"]
```

The customer can follow each step on the order page. Stock goes down with each order and comes back if the order is cancelled.

### Counter sale

1. The seller picks the shoes and sizes at the till.
2. They choose cash, UPI or card, and give a discount if they want to. For cash, the till works out the change.
3. The bill can be printed at once, and stock goes down.
4. If the shoes come back, a refund cancels the bill and returns the pairs to stock.

### Stock

```mermaid
flowchart LR
    N["New delivery"] -->|"adds pairs"| S(("Stock<br>per size"))
    X["Cancelled order<br>or refund"] -->|"adds pairs"| S
    S -->|"takes pairs"| W["Website order"]
    S -->|"takes pairs"| T["Counter sale"]
    S --> H["History:<br>what, when and who"]
```

The website and the counter share the same stock, so the same pair cannot be sold twice. The team sees which sizes are low or sold out.

### Chat

1. A customer writes from the chat button or from a product page.
2. The chat goes to the sales person with the fewest open chats, who stays with that customer.
3. If a sales person leaves the team, their chats move to someone else.

### Adding a shoe

1. The team enters the name, brand and sport.
2. They add each colour with its photos, price, sizes and stock.
3. After saving, the shoe is in the store. A new brand gets its own page.

## Architecture

```mermaid
flowchart LR
    C["Shoppers<br>phone, tablet, computer"] --> W["Website and<br>admin panel"]
    T["Store team"] --> W
    W --> A["Server<br>orders, stock, chat, rules"]
    A --> D[("Database")]
    A --> P["Product photos"]
```

The website shows the pages. The server checks every order, price and permission before it saves anything.

## Technology

**Programming languages:** TypeScript, Python, JavaScript, CSS, HTML and SQL.

| Part | Built with | Used for |
| --- | --- | --- |
| Website and admin panel | React, TypeScript | Pages and forms |
| | Tailwind CSS | Design for every screen size |
| | TanStack Query, Axios | Loading data and keeping it fresh |
| | React Router, Vite | Page addresses, building the website |
| Server | Python, Django, Django REST Framework | Store rules and data |
| | Node.js, Express | Delivering the website |
| | Pillow | Checking uploaded photos |
| Database | SQLite or PostgreSQL | Products, orders and customers |
| Hosting | Docker, GitHub Actions | Automatic tests and updates |

## Pictures

Select a picture to open it in full size.

### Store

| | Computer | Tablet | Phone |
| --- | --- | --- | --- |
| **Home** | <a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Home on a computer" width="460"></a> | <a href="screenshots/tablet/home.webp"><img src="screenshots/tablet/home.webp" alt="Home on a tablet" width="210"></a> | <a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Home on a phone" width="130"></a> |
| **Search** | <a href="screenshots/desktop/search-panel.webp"><img src="screenshots/desktop/search-panel.webp" alt="Search on a computer" width="460"></a> | <a href="screenshots/tablet/search-panel.webp"><img src="screenshots/tablet/search-panel.webp" alt="Search on a tablet" width="210"></a> | <a href="screenshots/phone/search-panel.webp"><img src="screenshots/phone/search-panel.webp" alt="Search on a phone" width="130"></a> |
| **All shoes** | <a href="screenshots/desktop/shop.webp"><img src="screenshots/desktop/shop.webp" alt="All shoes on a computer" width="460"></a> | <a href="screenshots/tablet/shop.webp"><img src="screenshots/tablet/shop.webp" alt="All shoes on a tablet" width="210"></a> | <a href="screenshots/phone/shop.webp"><img src="screenshots/phone/shop.webp" alt="All shoes on a phone" width="130"></a> |
| **Product** | <a href="screenshots/desktop/product.webp"><img src="screenshots/desktop/product.webp" alt="Product on a computer" width="460"></a> | <a href="screenshots/tablet/product.webp"><img src="screenshots/tablet/product.webp" alt="Product on a tablet" width="210"></a> | <a href="screenshots/phone/product.webp"><img src="screenshots/phone/product.webp" alt="Product on a phone" width="130"></a> |
| **Several colours** | <a href="screenshots/desktop/product-colours.webp"><img src="screenshots/desktop/product-colours.webp" alt="Several colours on a computer" width="460"></a> | <a href="screenshots/tablet/product-colours.webp"><img src="screenshots/tablet/product-colours.webp" alt="Several colours on a tablet" width="210"></a> | <a href="screenshots/phone/product-colours.webp"><img src="screenshots/phone/product-colours.webp" alt="Several colours on a phone" width="130"></a> |
| **Cart** | <a href="screenshots/desktop/cart.webp"><img src="screenshots/desktop/cart.webp" alt="Cart on a computer" width="460"></a> | <a href="screenshots/tablet/cart.webp"><img src="screenshots/tablet/cart.webp" alt="Cart on a tablet" width="210"></a> | <a href="screenshots/phone/cart.webp"><img src="screenshots/phone/cart.webp" alt="Cart on a phone" width="130"></a> |
| **Checkout** | <a href="screenshots/desktop/checkout.webp"><img src="screenshots/desktop/checkout.webp" alt="Checkout on a computer" width="460"></a> | <a href="screenshots/tablet/checkout.webp"><img src="screenshots/tablet/checkout.webp" alt="Checkout on a tablet" width="210"></a> | <a href="screenshots/phone/checkout.webp"><img src="screenshots/phone/checkout.webp" alt="Checkout on a phone" width="130"></a> |
| **Order progress** | <a href="screenshots/desktop/order.webp"><img src="screenshots/desktop/order.webp" alt="Order progress on a computer" width="460"></a> | <a href="screenshots/tablet/order.webp"><img src="screenshots/tablet/order.webp" alt="Order progress on a tablet" width="210"></a> | <a href="screenshots/phone/order.webp"><img src="screenshots/phone/order.webp" alt="Order progress on a phone" width="130"></a> |
| **Track order** | <a href="screenshots/desktop/track.webp"><img src="screenshots/desktop/track.webp" alt="Track order on a computer" width="460"></a> | <a href="screenshots/tablet/track.webp"><img src="screenshots/tablet/track.webp" alt="Track order on a tablet" width="210"></a> | <a href="screenshots/phone/track.webp"><img src="screenshots/phone/track.webp" alt="Track order on a phone" width="130"></a> |
| **My account** | <a href="screenshots/desktop/account.webp"><img src="screenshots/desktop/account.webp" alt="My account on a computer" width="460"></a> | <a href="screenshots/tablet/account.webp"><img src="screenshots/tablet/account.webp" alt="My account on a tablet" width="210"></a> | <a href="screenshots/phone/account.webp"><img src="screenshots/phone/account.webp" alt="My account on a phone" width="130"></a> |
| **Wishlist** | <a href="screenshots/desktop/wishlist.webp"><img src="screenshots/desktop/wishlist.webp" alt="Wishlist on a computer" width="460"></a> | <a href="screenshots/tablet/wishlist.webp"><img src="screenshots/tablet/wishlist.webp" alt="Wishlist on a tablet" width="210"></a> | <a href="screenshots/phone/wishlist.webp"><img src="screenshots/phone/wishlist.webp" alt="Wishlist on a phone" width="130"></a> |
| **Chat** | <a href="screenshots/desktop/chat.webp"><img src="screenshots/desktop/chat.webp" alt="Chat on a computer" width="460"></a> | <a href="screenshots/tablet/chat.webp"><img src="screenshots/tablet/chat.webp" alt="Chat on a tablet" width="210"></a> | <a href="screenshots/phone/chat.webp"><img src="screenshots/phone/chat.webp" alt="Chat on a phone" width="130"></a> |
| **Contact** | <a href="screenshots/desktop/contact.webp"><img src="screenshots/desktop/contact.webp" alt="Contact on a computer" width="460"></a> | <a href="screenshots/tablet/contact.webp"><img src="screenshots/tablet/contact.webp" alt="Contact on a tablet" width="210"></a> | <a href="screenshots/phone/contact.webp"><img src="screenshots/phone/contact.webp" alt="Contact on a phone" width="130"></a> |
| **Sign in** | <a href="screenshots/desktop/sign-in.webp"><img src="screenshots/desktop/sign-in.webp" alt="Sign in on a computer" width="460"></a> | <a href="screenshots/tablet/sign-in.webp"><img src="screenshots/tablet/sign-in.webp" alt="Sign in on a tablet" width="210"></a> | <a href="screenshots/phone/sign-in.webp"><img src="screenshots/phone/sign-in.webp" alt="Sign in on a phone" width="130"></a> |

### Brand pages

| | Computer | Tablet | Phone |
| --- | --- | --- | --- |
| **Nike** | <a href="screenshots/desktop/brand-nike.webp"><img src="screenshots/desktop/brand-nike.webp" alt="Nike on a computer" width="460"></a> | <a href="screenshots/tablet/brand-nike.webp"><img src="screenshots/tablet/brand-nike.webp" alt="Nike on a tablet" width="210"></a> | <a href="screenshots/phone/brand-nike.webp"><img src="screenshots/phone/brand-nike.webp" alt="Nike on a phone" width="130"></a> |
| **Adidas** | <a href="screenshots/desktop/brand-adidas.webp"><img src="screenshots/desktop/brand-adidas.webp" alt="Adidas on a computer" width="460"></a> | <a href="screenshots/tablet/brand-adidas.webp"><img src="screenshots/tablet/brand-adidas.webp" alt="Adidas on a tablet" width="210"></a> | <a href="screenshots/phone/brand-adidas.webp"><img src="screenshots/phone/brand-adidas.webp" alt="Adidas on a phone" width="130"></a> |
| **Jordan** | <a href="screenshots/desktop/brand-jordan.webp"><img src="screenshots/desktop/brand-jordan.webp" alt="Jordan on a computer" width="460"></a> | <a href="screenshots/tablet/brand-jordan.webp"><img src="screenshots/tablet/brand-jordan.webp" alt="Jordan on a tablet" width="210"></a> | <a href="screenshots/phone/brand-jordan.webp"><img src="screenshots/phone/brand-jordan.webp" alt="Jordan on a phone" width="130"></a> |
| **New Balance** | <a href="screenshots/desktop/brand-new-balance.webp"><img src="screenshots/desktop/brand-new-balance.webp" alt="New Balance on a computer" width="460"></a> | <a href="screenshots/tablet/brand-new-balance.webp"><img src="screenshots/tablet/brand-new-balance.webp" alt="New Balance on a tablet" width="210"></a> | <a href="screenshots/phone/brand-new-balance.webp"><img src="screenshots/phone/brand-new-balance.webp" alt="New Balance on a phone" width="130"></a> |
| **Aura** | <a href="screenshots/desktop/brand-aura.webp"><img src="screenshots/desktop/brand-aura.webp" alt="Aura on a computer" width="460"></a> | <a href="screenshots/tablet/brand-aura.webp"><img src="screenshots/tablet/brand-aura.webp" alt="Aura on a tablet" width="210"></a> | <a href="screenshots/phone/brand-aura.webp"><img src="screenshots/phone/brand-aura.webp" alt="Aura on a phone" width="130"></a> |

### Admin panel and team

| | Computer | Tablet | Phone |
| --- | --- | --- | --- |
| **Dashboard** | <a href="screenshots/desktop/admin-dashboard.webp"><img src="screenshots/desktop/admin-dashboard.webp" alt="Dashboard on a computer" width="460"></a> | <a href="screenshots/tablet/admin-dashboard.webp"><img src="screenshots/tablet/admin-dashboard.webp" alt="Dashboard on a tablet" width="210"></a> | <a href="screenshots/phone/admin-dashboard.webp"><img src="screenshots/phone/admin-dashboard.webp" alt="Dashboard on a phone" width="130"></a> |
| **Counter sale** | <a href="screenshots/desktop/admin-new-sale.webp"><img src="screenshots/desktop/admin-new-sale.webp" alt="Counter sale on a computer" width="460"></a> | <a href="screenshots/tablet/admin-new-sale.webp"><img src="screenshots/tablet/admin-new-sale.webp" alt="Counter sale on a tablet" width="210"></a> | <a href="screenshots/phone/admin-new-sale.webp"><img src="screenshots/phone/admin-new-sale.webp" alt="Counter sale on a phone" width="130"></a> |
| **Website orders** | <a href="screenshots/desktop/admin-orders.webp"><img src="screenshots/desktop/admin-orders.webp" alt="Website orders on a computer" width="460"></a> | <a href="screenshots/tablet/admin-orders.webp"><img src="screenshots/tablet/admin-orders.webp" alt="Website orders on a tablet" width="210"></a> | <a href="screenshots/phone/admin-orders.webp"><img src="screenshots/phone/admin-orders.webp" alt="Website orders on a phone" width="130"></a> |
| **Bills** | <a href="screenshots/desktop/admin-bills.webp"><img src="screenshots/desktop/admin-bills.webp" alt="Bills on a computer" width="460"></a> | <a href="screenshots/tablet/admin-bills.webp"><img src="screenshots/tablet/admin-bills.webp" alt="Bills on a tablet" width="210"></a> | <a href="screenshots/phone/admin-bills.webp"><img src="screenshots/phone/admin-bills.webp" alt="Bills on a phone" width="130"></a> |
| **Printed bill** | <a href="screenshots/desktop/admin-bill.webp"><img src="screenshots/desktop/admin-bill.webp" alt="Printed bill on a computer" width="460"></a> | <a href="screenshots/tablet/admin-bill.webp"><img src="screenshots/tablet/admin-bill.webp" alt="Printed bill on a tablet" width="210"></a> | <a href="screenshots/phone/admin-bill.webp"><img src="screenshots/phone/admin-bill.webp" alt="Printed bill on a phone" width="130"></a> |
| **Stock** | <a href="screenshots/desktop/admin-stock.webp"><img src="screenshots/desktop/admin-stock.webp" alt="Stock on a computer" width="460"></a> | <a href="screenshots/tablet/admin-stock.webp"><img src="screenshots/tablet/admin-stock.webp" alt="Stock on a tablet" width="210"></a> | <a href="screenshots/phone/admin-stock.webp"><img src="screenshots/phone/admin-stock.webp" alt="Stock on a phone" width="130"></a> |
| **Stock history** | <a href="screenshots/desktop/admin-stock-history.webp"><img src="screenshots/desktop/admin-stock-history.webp" alt="Stock history on a computer" width="460"></a> | <a href="screenshots/tablet/admin-stock-history.webp"><img src="screenshots/tablet/admin-stock-history.webp" alt="Stock history on a tablet" width="210"></a> | <a href="screenshots/phone/admin-stock-history.webp"><img src="screenshots/phone/admin-stock-history.webp" alt="Stock history on a phone" width="130"></a> |
| **Products** | <a href="screenshots/desktop/admin-products.webp"><img src="screenshots/desktop/admin-products.webp" alt="Products on a computer" width="460"></a> | <a href="screenshots/tablet/admin-products.webp"><img src="screenshots/tablet/admin-products.webp" alt="Products on a tablet" width="210"></a> | <a href="screenshots/phone/admin-products.webp"><img src="screenshots/phone/admin-products.webp" alt="Products on a phone" width="130"></a> |
| **Add product** | <a href="screenshots/desktop/admin-add-product.webp"><img src="screenshots/desktop/admin-add-product.webp" alt="Add product on a computer" width="460"></a> | <a href="screenshots/tablet/admin-add-product.webp"><img src="screenshots/tablet/admin-add-product.webp" alt="Add product on a tablet" width="210"></a> | <a href="screenshots/phone/admin-add-product.webp"><img src="screenshots/phone/admin-add-product.webp" alt="Add product on a phone" width="130"></a> |
| **Customers** | <a href="screenshots/desktop/admin-customers.webp"><img src="screenshots/desktop/admin-customers.webp" alt="Customers on a computer" width="460"></a> | <a href="screenshots/tablet/admin-customers.webp"><img src="screenshots/tablet/admin-customers.webp" alt="Customers on a tablet" width="210"></a> | <a href="screenshots/phone/admin-customers.webp"><img src="screenshots/phone/admin-customers.webp" alt="Customers on a phone" width="130"></a> |
| **Visitor activity** | <a href="screenshots/desktop/admin-activity.webp"><img src="screenshots/desktop/admin-activity.webp" alt="Visitor activity on a computer" width="460"></a> | <a href="screenshots/tablet/admin-activity.webp"><img src="screenshots/tablet/admin-activity.webp" alt="Visitor activity on a tablet" width="210"></a> | <a href="screenshots/phone/admin-activity.webp"><img src="screenshots/phone/admin-activity.webp" alt="Visitor activity on a phone" width="130"></a> |
| **Brands** | <a href="screenshots/desktop/admin-brands.webp"><img src="screenshots/desktop/admin-brands.webp" alt="Brands on a computer" width="460"></a> | <a href="screenshots/tablet/admin-brands.webp"><img src="screenshots/tablet/admin-brands.webp" alt="Brands on a tablet" width="210"></a> | <a href="screenshots/phone/admin-brands.webp"><img src="screenshots/phone/admin-brands.webp" alt="Brands on a phone" width="130"></a> |
| **Page texts** | <a href="screenshots/desktop/admin-content.webp"><img src="screenshots/desktop/admin-content.webp" alt="Page texts on a computer" width="460"></a> | <a href="screenshots/tablet/admin-content.webp"><img src="screenshots/tablet/admin-content.webp" alt="Page texts on a tablet" width="210"></a> | <a href="screenshots/phone/admin-content.webp"><img src="screenshots/phone/admin-content.webp" alt="Page texts on a phone" width="130"></a> |
| **Team** | <a href="screenshots/desktop/admin-users.webp"><img src="screenshots/desktop/admin-users.webp" alt="Team on a computer" width="460"></a> | <a href="screenshots/tablet/admin-users.webp"><img src="screenshots/tablet/admin-users.webp" alt="Team on a tablet" width="210"></a> | <a href="screenshots/phone/admin-users.webp"><img src="screenshots/phone/admin-users.webp" alt="Team on a phone" width="130"></a> |
| **Sales chat** | <a href="screenshots/desktop/sales-chats.webp"><img src="screenshots/desktop/sales-chats.webp" alt="Sales chat on a computer" width="460"></a> | <a href="screenshots/tablet/sales-chats.webp"><img src="screenshots/tablet/sales-chats.webp" alt="Sales chat on a tablet" width="210"></a> | <a href="screenshots/phone/sales-chats.webp"><img src="screenshots/phone/sales-chats.webp" alt="Sales chat on a phone" width="130"></a> |
| **Customer questions** | <a href="screenshots/desktop/support-queries.webp"><img src="screenshots/desktop/support-queries.webp" alt="Customer questions on a computer" width="460"></a> | <a href="screenshots/tablet/support-queries.webp"><img src="screenshots/tablet/support-queries.webp" alt="Customer questions on a tablet" width="210"></a> | <a href="screenshots/phone/support-queries.webp"><img src="screenshots/phone/support-queries.webp" alt="Customer questions on a phone" width="130"></a> |

## Copyright

The design, texts and pictures of Stryde may not be reused without the owner's permission.

Nike, Jordan, Adidas and New Balance are trademarks of their owners. Stryde is not connected to or approved by them, and their product photos belong to them.
