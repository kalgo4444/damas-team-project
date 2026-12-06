# DAMAS Team Project

A furniture storefront for browsing collections, exploring products, saving
favourites and placing orders.

## What it does

- **Home** — hero banner, room categories (Dining, Living, Bedroom) and a
  featured product grid with "show more".
- **Shop** — full catalog with instant search and a live results count.
- **Product page** — image gallery, price, description, size and colour
  selection, quantity control, add to cart or wishlist, and related items.
- **Cart** — change quantities, remove items and see totals update live.
- **Checkout** — billing and delivery form with order summary; orders are sent
  as a formatted message to the shop, and an empty cart redirects back.
- **Wishlist** — saved products kept between visits.
- **Blog** — articles, categories and recent posts.
- **Contact** — address, phone, working hours and a message form.
- **404** — friendly not-found page with links back.

The layout adapts from desktop to mobile: a collapsible menu on small screens,
a bottom navigation bar, and cart/wishlist counters in the header.

## Routes

| Route          | Page           |
| -------------- | -------------- |
| `/`            | Home           |
| `/shop`        | Shop           |
| `/product/:id` | Product detail |
| `/cart`        | Cart           |
| `/checkout`    | Checkout       |
| `/wishlist`    | Wishlist       |
| `/blog`        | Blog           |
| `/contact`     | Contact        |
| `*`            | Not found      |

## Notes

- Cart and wishlist contents persist across reloads.
- Product data comes from a public demo catalog.
- Orders and contact messages are sent to the shop as chat messages; nothing is
  stored in a database.
