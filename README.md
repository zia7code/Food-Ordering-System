# FreshBite - Online Food Ordering

## About the Project

FreshBite is a frontend web development internship project that simulates an online food ordering platform. It demonstrates the main customer journey from discovering restaurants and browsing menus to managing a cart, completing checkout, and viewing simulated account and order information.

The project focuses on reusable interface patterns, data-driven rendering, responsive design, and browser-based state management without a server.

## Features

### Core Features

- Responsive navigation with FreshBite branding, cart count, authentication links, and mobile menu.
- Home page with hero section, restaurant categories, featured restaurants, featured dishes, offers, benefits, reviews, and calls to action.
- Restaurant listing with:
  - Search by restaurant name, cuisine, location, or description.
  - Cuisine, rating, and price-range filters.
  - Sorting by name, rating, and delivery speed.
  - Empty-result state and clear-filters action.
- Restaurant menu page selected through a URL query parameter such as `menu.html?restaurant=rest-001`.
- Menu search, category filtering, dietary filters, and sorting by price or rating.
- Product detail page with ingredients, nutrition, quantity controls, cart action, and product reviews.
- Shopping cart with quantity adjustment, item removal, clear-cart action, coupon application, and dynamic totals.
- Checkout with delivery information, delivery-time selection, payment-method simulation, validation, and order confirmation.
- Simulated authentication with registration, login, logout, Remember me behavior, and account redirect.
- Account page with profile details, order history, saved addresses, wishlist, and simulated order tracking.
- Contact form with frontend validation and a simulated success message.

### Additional/Bonus Features

- Dietary labels for Veg, Non-Veg, and Vegan dishes.
- Wishlist add/remove actions with duplicate prevention.
- Move wishlist items to the cart.
- Coupon codes and discount calculation.
- Sample and locally submitted product reviews.
- Product average-rating calculation.
- Simulated order tracking statuses.
- Simulated payment methods for Cash on Delivery, UPI, and Card.

## Pages

| Page | Description |
| --- | --- |
| `index.html` | FreshBite home page and featured content. |
| `restaurants.html` | Searchable and filterable restaurant listing. |
| `menu.html` | Menu for the restaurant selected by URL parameter. |
| `product.html` | Food item details, reviews, wishlist, and cart action. |
| `cart.html` | Cart items, coupons, totals, and checkout link. |
| `checkout.html` | Delivery details, delivery time, payment simulation, and order placement. |
| `account.html` | Profile, order history, saved addresses, wishlist, and tracking. |
| `login.html` | Simulated user login. |
| `register.html` | Simulated account registration. |
| `about.html` | FreshBite project story, mission, vision, team, milestones, and statistics. |
| `contact.html` | Contact information, validated contact form, and map placeholder. |

## Technologies Used

- HTML5 for semantic page structure and forms.
- CSS3 for the shared design system, responsive layouts, states, and component styling.
- Vanilla JavaScript for rendering, filtering, validation, cart behavior, authentication simulation, wishlist behavior, reviews, and checkout flow.
- Browser `localStorage` and `sessionStorage` for frontend-only state.

No framework, backend, database, or real payment gateway is used.

## Project Structure

```text
FreshBite/
├── index.html
├── restaurants.html
├── menu.html
├── product.html
├── cart.html
├── checkout.html
├── account.html
├── login.html
├── register.html
├── about.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   ├── data.js
│   ├── main.js
│   ├── restaurants.js
│   ├── menu.js
│   ├── product.js
│   ├── cart.js
│   ├── checkout.js
│   └── auth.js
└── assets/
    ├── images/
    └── icons/
```

## How It Works

1. Browse restaurants from the home page or restaurant listing.
2. Use search, filters, or sorting to find a restaurant.
3. Open a restaurant menu using its URL query parameter.
4. Search or filter dishes and open a product detail page.
5. Add food to the cart and adjust quantities.
6. Apply a coupon and review calculated totals.
7. Continue to checkout, enter delivery information, and select a simulated payment method.
8. Place a simulated order, which generates an order ID and clears the cart.
9. Open the account page to view profile details, order history, saved addresses, wishlist items, and simulated tracking.

## Data and Storage

Restaurant, food, category, offer, and sample review information is stored in JavaScript arrays and objects in `js/data.js`. Other scripts read these shared values to render pages dynamically.

Browser storage is used for frontend-only simulation state, including:

- Cart items: `freshbiteCart`
- Registered demo accounts: `freshbiteUsers`
- Remembered login state: `freshbiteRememberedUser`
- Session-only login state: `freshbiteSessionUser`
- Orders: `freshbiteOrders`
- Wishlist: `freshbiteWishlist`
- Submitted product reviews: `freshbiteSubmittedReviews`
- Saved addresses: user-specific `freshbiteAddresses_<user-id>` keys

This project has no backend or database. Authentication, payment, contact submission, reviews, orders, and tracking are simulations stored in the browser. The simulated authentication is not secure and should not be used for real credentials.

## Responsive Design

The shared stylesheet uses a mobile-first approach with responsive breakpoints for tablet and desktop layouts. It provides responsive navigation, wrapping controls, flexible cards, grid layouts, bounded containers, responsive forms, accessible focus states, and reduced-motion support for smaller screens and larger desktop widths.

## Installation and Setup

1. Open the `FreshBite` folder in VS Code.
2. Open `index.html` directly in a browser, or use the **Live Server** extension in VS Code for a local development server.
3. Open `index.html` through Live Server and use the navigation to explore the project.

The project does not require package installation or a build step.

## Screenshots

A `screenshots` folder is not currently included in the project. Screenshots can be added later by creating that folder at the project root and adding image files such as `screenshots/home.png`.

Example Markdown reference after adding the file:

```markdown
![FreshBite Home Page](screenshots/home.png)
```

## Future Improvements

The following are possible future improvements and are not part of the current frontend-only implementation:

- Backend integration for real orders and account management.
- A real database for restaurants, menus, users, and orders.
- Secure server-side authentication and password handling.
- Integration with a real payment gateway.
- Real-time order tracking.
- Restaurant and administrator dashboards.
- Server-side contact, review, and support workflows.

## Author

Saibabu Dharla

## Internship Project

This project was developed as part of a Web Development Internship.

## License

No license file is currently included. This project is intended for educational and internship purposes.
## Screenshots
## 📸 Screenshots

### Home Page
![FreshBite Home Page](screenshots/Home_page1.png)

### Home Page - Menu
![FreshBite Home Page](screenshots/Home_page2.png)

### Restaurant Listing
![FreshBite Restaurant Listing](screenshots/Restaurant_page1.png)

### Restaurant Menu
![FreshBite Restaurant Menu](screenshots/Restaurant_page2.png)

### Cart
![FreshBite Cart](screenshots/Cart.png)

### Login
![FreshBite Login](screenshots/Login_page.png)

### Contact
![FreshBite Contact Page](screenshots/Contact_page.png)