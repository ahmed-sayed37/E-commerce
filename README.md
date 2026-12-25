# FreshCart

An online store built with React. The products, accounts, cart and orders come from the Route Academy e-commerce API.

**Live:** https://ahmed-sayed37.github.io/E-commerce/ (the store opens after you sign up or log in)

## Features

- Sign up, login, and a password reset with a code sent by email
- Products with search and a category filter, and separate pages for categories and brands
- Product page with images and details
- Cart: add, change the quantity, remove one item or clear it all
- Favorites, saved in the browser
- Checkout with cash on delivery or online payment
- Orders page
- Dark mode

## Built with

- React 19 and Vite
- React Router
- TanStack Query and Axios
- Formik and Yup for the forms
- Tailwind CSS
- Swiper and React Hot Toast

## Run it

```bash
npm install
npm run dev
```

## Where things are

```
src/
├── pages/        one folder for every page
├── component/    navbar, footer, product card, cart item, checkout
├── Context/      login, cart and favorites
├── Hooks/        API calls and the theme
└── Protected/    keeps the store pages behind login
```

## Deployment

Every push to `main` builds the app and publishes it on GitHub Pages, with the workflow in `.github/workflows/deploy.yml`.
