# Do-shop — React Shopping Cart

A frontend shopping-cart project using React Query for product data and Zustand for cart state.

[Live demo](https://do-shop-eight.vercel.app/) · [Source](https://github.com/Anant23452/Do-shop)

## Implemented

- Fetch and cache products from Fake Store API.
- Add a product, increase or decrease quantity, and remove an item.
- Share cart state across routes and calculate totals in the interface.
- Display loading and error states.

Cart data is held in memory and resets on a page reload. Checkout is a preview screen: this project does not create orders, accept payments, manage inventory, or authenticate customers.

## Screenshots

| Products | Cart | Empty cart |
| --- | --- | --- |
| ![Product list](screenshots/home.png) | ![Shopping cart](screenshots/cart.png) | ![Empty cart](screenshots/empty-cart.png) |

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Anant23452/Do-shop.git
cd Do-shop
npm ci
npm run dev
~~~

Open the URL shown by Vite. The current public product API does not require an environment file.

~~~sh
npm run lint
npm run build
npm run preview
~~~

There is no automated test suite in this repository yet.

## Code map

| Path | Purpose |
| --- | --- |
| [src/pages/Home.jsx](src/pages/Home.jsx) | Product query and request states |
| [src/services/api.js](src/services/api.js) | Product API call |
| [src/stores/CartStore.js](src/stores/CartStore.js) | Cart actions and quantities |
| [src/pages/Cart.jsx](src/pages/Cart.jsx) | Cart view and totals |
| [src/pages/Checkout.jsx](src/pages/Checkout.jsx) | Checkout preview and current limitation |

**Stack:** React, Vite, React Router, TanStack Query, Zustand, and Tailwind CSS.

## Roadmap

- [ ] Persist cart data and validate restored quantities.
- [ ] Test quantity changes, removal, and totals.
- [ ] Add product search and filtering.
- [ ] Build an order backend before connecting a payment provider.

Fake Store API provides the demonstration product data. This is a learning and portfolio project, not a live store.
