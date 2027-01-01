
# Artist Era — Art Supplies Store
Artist Era is a responsive Persian RTL storefront concept for an online art and drawing supplies shop. It is built with React and Vite, with a calm editorial visual direction inspired by independent art and stationery stores.

## Preview
The interface includes a product catalogue, category filters, sorting, search, wishlist interactions, a shopping cart drawer, an editorial brand story, an inspiration journal, and a newsletter form.

## Features

- Responsive layouts for desktop, tablet, and mobile.
- Persian language interface with right-to-left layout.
- Product catalogue with category filtering and sorting.
- Live product search.
- Add-to-cart controls, quantity updates, item removal, and cart total.
- Wishlist toggle with a live item count.
- Newsletter form with basic client-side validation.
- Animated product cards, hover states, floating details, and drawer transitions.
- Reduced-motion accessibility support.
- Product data separated from UI components for easier extension.

## Tech stack

- React 18
- Vite
- JavaScript (ES modules)
- CSS
- Lucide React icons

## Getting started

You need Node.js 18 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

To create a production build:

```bash
npm run build
npm run preview
```

## Project structure

```text
artist-era-store/
├── public/
├── src/
│   ├── App.jsx
│   ├── data.js
│   ├── main.jsx
│   └── styles.css
├── index.html
├── package.json
├── LICENSE
└── README.md
```

## Images

The demo uses remotely hosted photographs from Unsplash via `images.unsplash.com`. They are loaded from the image host at runtime, so an internet connection is required. Image URLs are centralized in `src/data.js` for product cards; editorial and hero images are referenced in `src/App.jsx`.

Before using this project commercially, review the relevant image pages and the [Unsplash License](https://unsplash.com/license), and replace any image that does not fit your intended use. The product photos are illustrative placeholders, not photographs of actual inventory.

## Important notes
This is a front-end portfolio project. The cart and newsletter interactions are client-side demonstrations only. No real checkout, payment gateway, inventory API, authentication, or email subscription backend is connected.

For a production store, consider adding:
- A backend API and database for products and orders.
- Authentication and customer accounts.
- A payment provider and secure checkout flow.
- Server-side validation, stock management, and order emails.
- Real product photography and shipping/return policies.

## License
This project is released under the MIT License. See [LICENSE](./LICENSE).



## Darya Kordeh
