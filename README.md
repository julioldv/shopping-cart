# JCL Store

A responsive shopping cart application built with React and TypeScript.

## Live Demo

[View Live Demo](https://shopping-cart-jcl-298d.vercel.app/)

## Screenshots

### Product catalog

![Product catalog](docs/screenshots/shop.png)

### Shopping cart

![Shopping cart](docs/screenshots/cart.png)

## Features

- Browse products fetched from a public API
- Adjust product quantities before adding them to the cart
- Add, update, and remove cart items
- View live cart totals and item counts
- Navigate between Home, Shop, and Cart pages
- Responsive layout for desktop and mobile
- Component interaction tests with Vitest and React Testing Library

## Built With

- React
- TypeScript
- React Router
- Vite
- Vitest
- React Testing Library
- CSS
- Fake Store API

## Architecture and engineering decisions

- **Component-based architecture:** reusable React components with clear responsibilities.
- **Typed data flow:** TypeScript interfaces and types for component props, products, and shopping cart state.
- **State management:** shared cart state managed through state lifting and prop-based communication.
- **Derived state:** cart totals and item counts calculated from existing state rather than stored separately.
- **API integration:** asynchronous product fetching with loading and error handling.
- **Client-side routing:** navigation between pages using React Router.

## Running Locally

```bash
git clone https://github.com/julioldv/shopping-cart.git
cd shopping-cart
npm install
npm run dev
```

## Available Scripts

```
npm run dev
npm run test
npm run test:run
npm run lint
npm run build
```

## Testing

The application uses Vitest and React Testing Library
to validate component behavior and user interactions.

Run tests in watch mode:

```bash
npm run test
```

Run the test suite once:

```bash
npm run test:run
```

## What I Practiced

This project helped me practice:

- React component composition
- State lifting and prop-based data flow
- TypeScript types for React props and application data
- Fetching and rendering API data
- Client-side routing
- Derived state
- Testing user interactions

## Project limitations

This project is an educational e-commerce frontend
that uses the Fake Store API for product data.

It does not implement a dedicated backend,
user authentication, payment processing, or
commercial order management.
