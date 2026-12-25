# Stryde

An online shoe store with its own admin panel, counter till and customer chat. It works on phones, tablets and computers.

<a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Stryde home page on a computer" width="640"></a>
<a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Stryde home page on a phone" width="184"></a>

This page shows what Stryde looks like and what it does. The source code is private. The people and orders in the pictures are invented.

**Contents:** [For shoppers](#for-shoppers) · [For the store team](#for-the-store-team) · [How an order works](#how-an-order-works) · [Technology](#technology) · [Pictures](#pictures) · [Copyright](#copyright)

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

## How an order works

```mermaid
flowchart LR
    A["Choose shoe<br>and size"] --> B["Check out"] --> C["Store<br>confirms"] --> D["Shipped"] --> E["Delivered<br>and paid"]
```

The customer can follow each step on the order page. Stock goes down with each order and comes back if the order is cancelled.

## Technology

| Part | Built with |
| --- | --- |
| Website and admin panel | React, TypeScript, Tailwind CSS |
| Server | Python, Django REST Framework, Node.js |
| Database | SQLite or PostgreSQL |
| Hosting | Docker |

## Pictures

Select a picture to open it in full size.

### Store

| | Computer | Phone |
| --- | --- | --- |
| **Home** | <a href="screenshots/desktop/home.webp"><img src="screenshots/desktop/home.webp" alt="Home on a computer" width="560"></a> | <a href="screenshots/phone/home.webp"><img src="screenshots/phone/home.webp" alt="Home on a phone" width="150"></a> |
| **Search** | <a href="screenshots/desktop/search-panel.webp"><img src="screenshots/desktop/search-panel.webp" alt="Search on a computer" width="560"></a> | <a href="screenshots/phone/search-panel.webp"><img src="screenshots/phone/search-panel.webp" alt="Search on a phone" width="150"></a> |
| **All shoes** | <a href="screenshots/desktop/shop.webp"><img src="screenshots/desktop/shop.webp" alt="All shoes on a computer" width="560"></a> | <a href="screenshots/phone/shop.webp"><img src="screenshots/phone/shop.webp" alt="All shoes on a phone" width="150"></a> |
| **Product** | <a href="screenshots/desktop/product.webp"><img src="screenshots/desktop/product.webp" alt="Product on a computer" width="560"></a> | <a href="screenshots/phone/product.webp"><img src="screenshots/phone/product.webp" alt="Product on a phone" width="150"></a> |
| **Several colours** | <a href="screenshots/desktop/product-colours.webp"><img src="screenshots/desktop/product-colours.webp" alt="Several colours on a computer" width="560"></a> | <a href="screenshots/phone/product-colours.webp"><img src="screenshots/phone/product-colours.webp" alt="Several colours on a phone" width="150"></a> |
| **Cart** | <a href="screenshots/desktop/cart.webp"><img src="screenshots/desktop/cart.webp" alt="Cart on a computer" width="560"></a> | <a href="screenshots/phone/cart.webp"><img src="screenshots/phone/cart.webp" alt="Cart on a phone" width="150"></a> |
| **Checkout** | <a href="screenshots/desktop/checkout.webp"><img src="screenshots/desktop/checkout.webp" alt="Checkout on a computer" width="560"></a> | <a href="screenshots/phone/checkout.webp"><img src="screenshots/phone/checkout.webp" alt="Checkout on a phone" width="150"></a> |
| **Order progress** | <a href="screenshots/desktop/order.webp"><img src="screenshots/desktop/order.webp" alt="Order progress on a computer" width="560"></a> | <a href="screenshots/phone/order.webp"><img src="screenshots/phone/order.webp" alt="Order progress on a phone" width="150"></a> |
| **Track order** | <a href="screenshots/desktop/track.webp"><img src="screenshots/desktop/track.webp" alt="Track order on a computer" width="560"></a> | <a href="screenshots/phone/track.webp"><img src="screenshots/phone/track.webp" alt="Track order on a phone" width="150"></a> |
| **My account** | <a href="screenshots/desktop/account.webp"><img src="screenshots/desktop/account.webp" alt="My account on a computer" width="560"></a> | <a href="screenshots/phone/account.webp"><img src="screenshots/phone/account.webp" alt="My account on a phone" width="150"></a> |
| **Wishlist** | <a href="screenshots/desktop/wishlist.webp"><img src="screenshots/desktop/wishlist.webp" alt="Wishlist on a computer" width="560"></a> | <a href="screenshots/phone/wishlist.webp"><img src="screenshots/phone/wishlist.webp" alt="Wishlist on a phone" width="150"></a> |
| **Chat** | <a href="screenshots/desktop/chat.webp"><img src="screenshots/desktop/chat.webp" alt="Chat on a computer" width="560"></a> | <a href="screenshots/phone/chat.webp"><img src="screenshots/phone/chat.webp" alt="Chat on a phone" width="150"></a> |
| **Contact** | <a href="screenshots/desktop/contact.webp"><img src="screenshots/desktop/contact.webp" alt="Contact on a computer" width="560"></a> | <a href="screenshots/phone/contact.webp"><img src="screenshots/phone/contact.webp" alt="Contact on a phone" width="150"></a> |
| **Sign in** | <a href="screenshots/desktop/sign-in.webp"><img src="screenshots/desktop/sign-in.webp" alt="Sign in on a computer" width="560"></a> | <a href="screenshots/phone/sign-in.webp"><img src="screenshots/phone/sign-in.webp" alt="Sign in on a phone" width="150"></a> |

### Brand pages

| | Computer | Phone |
| --- | --- | --- |
| **Nike** | <a href="screenshots/desktop/brand-nike.webp"><img src="screenshots/desktop/brand-nike.webp" alt="Nike on a computer" width="560"></a> | <a href="screenshots/phone/brand-nike.webp"><img src="screenshots/phone/brand-nike.webp" alt="Nike on a phone" width="150"></a> |
| **Adidas** | <a href="screenshots/desktop/brand-adidas.webp"><img src="screenshots/desktop/brand-adidas.webp" alt="Adidas on a computer" width="560"></a> | <a href="screenshots/phone/brand-adidas.webp"><img src="screenshots/phone/brand-adidas.webp" alt="Adidas on a phone" width="150"></a> |
| **Jordan** | <a href="screenshots/desktop/brand-jordan.webp"><img src="screenshots/desktop/brand-jordan.webp" alt="Jordan on a computer" width="560"></a> | <a href="screenshots/phone/brand-jordan.webp"><img src="screenshots/phone/brand-jordan.webp" alt="Jordan on a phone" width="150"></a> |
| **New Balance** | <a href="screenshots/desktop/brand-new-balance.webp"><img src="screenshots/desktop/brand-new-balance.webp" alt="New Balance on a computer" width="560"></a> | <a href="screenshots/phone/brand-new-balance.webp"><img src="screenshots/phone/brand-new-balance.webp" alt="New Balance on a phone" width="150"></a> |
| **Aura** | <a href="screenshots/desktop/brand-aura.webp"><img src="screenshots/desktop/brand-aura.webp" alt="Aura on a computer" width="560"></a> | <a href="screenshots/phone/brand-aura.webp"><img src="screenshots/phone/brand-aura.webp" alt="Aura on a phone" width="150"></a> |

### Admin panel and team

| | Computer | Phone |
| --- | --- | --- |
| **Dashboard** | <a href="screenshots/desktop/admin-dashboard.webp"><img src="screenshots/desktop/admin-dashboard.webp" alt="Dashboard on a computer" width="560"></a> | <a href="screenshots/phone/admin-dashboard.webp"><img src="screenshots/phone/admin-dashboard.webp" alt="Dashboard on a phone" width="150"></a> |
| **Counter sale** | <a href="screenshots/desktop/admin-new-sale.webp"><img src="screenshots/desktop/admin-new-sale.webp" alt="Counter sale on a computer" width="560"></a> | <a href="screenshots/phone/admin-new-sale.webp"><img src="screenshots/phone/admin-new-sale.webp" alt="Counter sale on a phone" width="150"></a> |
| **Website orders** | <a href="screenshots/desktop/admin-orders.webp"><img src="screenshots/desktop/admin-orders.webp" alt="Website orders on a computer" width="560"></a> | <a href="screenshots/phone/admin-orders.webp"><img src="screenshots/phone/admin-orders.webp" alt="Website orders on a phone" width="150"></a> |
| **Bills** | <a href="screenshots/desktop/admin-bills.webp"><img src="screenshots/desktop/admin-bills.webp" alt="Bills on a computer" width="560"></a> | <a href="screenshots/phone/admin-bills.webp"><img src="screenshots/phone/admin-bills.webp" alt="Bills on a phone" width="150"></a> |
| **Printed bill** | <a href="screenshots/desktop/admin-bill.webp"><img src="screenshots/desktop/admin-bill.webp" alt="Printed bill on a computer" width="560"></a> | <a href="screenshots/phone/admin-bill.webp"><img src="screenshots/phone/admin-bill.webp" alt="Printed bill on a phone" width="150"></a> |
| **Stock** | <a href="screenshots/desktop/admin-stock.webp"><img src="screenshots/desktop/admin-stock.webp" alt="Stock on a computer" width="560"></a> | <a href="screenshots/phone/admin-stock.webp"><img src="screenshots/phone/admin-stock.webp" alt="Stock on a phone" width="150"></a> |
| **Stock history** | <a href="screenshots/desktop/admin-stock-history.webp"><img src="screenshots/desktop/admin-stock-history.webp" alt="Stock history on a computer" width="560"></a> | <a href="screenshots/phone/admin-stock-history.webp"><img src="screenshots/phone/admin-stock-history.webp" alt="Stock history on a phone" width="150"></a> |
| **Products** | <a href="screenshots/desktop/admin-products.webp"><img src="screenshots/desktop/admin-products.webp" alt="Products on a computer" width="560"></a> | <a href="screenshots/phone/admin-products.webp"><img src="screenshots/phone/admin-products.webp" alt="Products on a phone" width="150"></a> |
| **Add product** | <a href="screenshots/desktop/admin-add-product.webp"><img src="screenshots/desktop/admin-add-product.webp" alt="Add product on a computer" width="560"></a> | <a href="screenshots/phone/admin-add-product.webp"><img src="screenshots/phone/admin-add-product.webp" alt="Add product on a phone" width="150"></a> |
| **Customers** | <a href="screenshots/desktop/admin-customers.webp"><img src="screenshots/desktop/admin-customers.webp" alt="Customers on a computer" width="560"></a> | <a href="screenshots/phone/admin-customers.webp"><img src="screenshots/phone/admin-customers.webp" alt="Customers on a phone" width="150"></a> |
| **Visitor activity** | <a href="screenshots/desktop/admin-activity.webp"><img src="screenshots/desktop/admin-activity.webp" alt="Visitor activity on a computer" width="560"></a> | <a href="screenshots/phone/admin-activity.webp"><img src="screenshots/phone/admin-activity.webp" alt="Visitor activity on a phone" width="150"></a> |
| **Brands** | <a href="screenshots/desktop/admin-brands.webp"><img src="screenshots/desktop/admin-brands.webp" alt="Brands on a computer" width="560"></a> | <a href="screenshots/phone/admin-brands.webp"><img src="screenshots/phone/admin-brands.webp" alt="Brands on a phone" width="150"></a> |
| **Page texts** | <a href="screenshots/desktop/admin-content.webp"><img src="screenshots/desktop/admin-content.webp" alt="Page texts on a computer" width="560"></a> | <a href="screenshots/phone/admin-content.webp"><img src="screenshots/phone/admin-content.webp" alt="Page texts on a phone" width="150"></a> |
| **Team** | <a href="screenshots/desktop/admin-users.webp"><img src="screenshots/desktop/admin-users.webp" alt="Team on a computer" width="560"></a> | <a href="screenshots/phone/admin-users.webp"><img src="screenshots/phone/admin-users.webp" alt="Team on a phone" width="150"></a> |
| **Sales chat** | <a href="screenshots/desktop/sales-chats.webp"><img src="screenshots/desktop/sales-chats.webp" alt="Sales chat on a computer" width="560"></a> | <a href="screenshots/phone/sales-chats.webp"><img src="screenshots/phone/sales-chats.webp" alt="Sales chat on a phone" width="150"></a> |
| **Customer questions** | <a href="screenshots/desktop/support-queries.webp"><img src="screenshots/desktop/support-queries.webp" alt="Customer questions on a computer" width="560"></a> | <a href="screenshots/phone/support-queries.webp"><img src="screenshots/phone/support-queries.webp" alt="Customer questions on a phone" width="150"></a> |

## Copyright

The design, texts and pictures of Stryde may not be reused without the owner's permission.

Nike, Jordan, Adidas and New Balance are trademarks of their owners. Stryde is not connected to or approved by them, and their product photos belong to them.
