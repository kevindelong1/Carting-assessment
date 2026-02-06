# TechStep Shopping Cart Assessment

This project implements a full-stack shopping cart solution with a focus on the new "BuyALL" feature.

## Features

- **Storefront**: Browse products, view details, and add items to the cart.
- **Cart Management**: Add, remove, and update quantities of items.
- **BuyALL Feature**: A one-click (with confirmation) option to purchase all items in the cart.
- **Authentication**: User registration and login.
- **Checkout**: Secure Stripe integration for payment processing.

## Tech Stack

- **Frontend**: React (Vite), Redux Toolkit, Tailwind CSS.
- **Backend**: Node.js, Express, MongoDB.
- **Payment**: Stripe API.

## Setup Instructions

1.  **Install Dependencies**:
    ```bash
    npm install
    cd server
    npm install
    cd ..
    ```

2.  **Environment Configuration**:
    -   Create a `.env` file in the root directory for client config (`VITE_SERVER_URL`).
    -   Create a `.env` file in the `server/` directory for backend config (`MONGO_URI`, `JWT_SECRET`, `STRIPE_KEY`).

3.  **Run the Project**:
    ```bash
    npm run dev
    ```
    This command concurrently starts both the client (port 5173) and the server (port 3000).

## Usage

1.  Register/Login to your account.
2.  Add products to your cart.
3.  Go to the Cart page.
4.  Click **"BuyALL"** to initiate the checkout flow for all items.
5.  Confirm the purchase in the modal to proceed to Stripe checkout.
