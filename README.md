# TECH ALO SHOP — E-commerce Website

Single-file static shop (`index.html`), hosted free on GitHub Pages:
https://techalo-bot.github.io/tech-alo-shop/

Layout/design follows the reference style Walter chose (ghorerbazar.com):
header with search + Track Order/Sign In/Wishlist/Cart, dark-green category
nav, hero banners, Featured Categories, Top Selling Products, Our Brands,
All Natural Honey, Exclusive Combo Deals, Premium Dates, promo banner,
Cooking Essentials, Organic Certified, Just For You + LOAD MORE,
testimonials, 5-column footer, floating cart tab.

## Customize (edit index.html)
- `CONFIG` at top of the script: shop name, WhatsApp number (TODO — set it
  and orders/chat go to WhatsApp), phone, email, address, delivery charges
  (inside Dhaka ৳60 / outside ৳120).
- `PRODUCTS` / `COMBOS` arrays: sample organic-food products — replace with
  real products, prices and images.
- Cart, wishlist, orders and sign-in are stored in the visitor's browser
  (localStorage); there is no backend on free static hosting. Set the
  WhatsApp number to receive orders.
