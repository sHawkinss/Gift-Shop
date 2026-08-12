# Gifts-Shop

GiftShop is an academic ecommerce web application for two user roles: **Customer** and
**Manager**. The project includes a React frontend, an Express + TypeScript backend,
and manual QA documentation prepared for functional testing.

## Tech Stack

- **Frontend:** ReactJS, Vite, React Router
- **Backend:** ExpressJS, TypeScript, Prisma
- **Database:** PostgreSQL
- **Testing:** Manual test cases in Google Sheets.

## Main Features

### Customer

- Register, login, logout, and change password
- Browse products and view product details
- Search and filter products
- Add products to cart and update cart quantity
- Checkout and payment flow
- View order history and order details

### Manager

- Manage products
- Manage categories
- View and update customer orders
- View revenue/reporting pages

## Project Structure

- `frontend/` - Vite + React application, page modules, shared components, and API services
- `backend/` - Express + TypeScript API, Prisma schema, repositories, services, facades, controllers, and tests


### Test Case Document

- **Test case sheet:** [https://docs.google.com/spreadsheets/d/1oY_xsTgzliCCfIZ4h6uV00vkICvXGUYtdguiC0jex5I/edit?usp=sharing]
- **Format:** Test Case ID, Module, Test Scenario, Preconditions, Test Steps, Test Data,
  Expected Result, Actual Result, Status, Priority, and Notes
- **Status values:** Pass, Fail, Blocked, Not Run

### Tested Modules

- Authentication: register, login, logout, change password
- Product browsing: product list, product detail, search, and filtering
- Cart: add item, update quantity, remove item, empty cart validation
- Checkout: order placement, payment method, order confirmation
- Orders: order history and order detail
- Manager: product management, category management, order management, revenue page
- Access control: protected routes and role-based permissions
- Form validation and error messages

### QA Responsibilities

- Analyzed project requirements and user flows to identify test scenarios
- Designed manual test cases in Google Sheets
- Executed functional testing for Customer and Manager workflows
- Verified form validation, role-based access, and key API responses
- Logged defects with reproduction steps, expected result, actual result, severity, and evidence
- Prepared a test summary for completed test execution



## Getting Started

### Backend

From `backend/`:

```bash
npm install
npm run dev
```

Useful backend commands:

```bash
npm run typecheck
npm run build
npm test
npm run db:validate
npm run db:generate
npm run db:migrate
npm run db:seed
npm run db:studio
```

Backend environment variables are documented in `backend/.env.example`:

- `DATABASE_URL` - PostgreSQL connection string used by Prisma
- `PORT` - Express API port, defaults to `8080`
- `JWT_SECRET` - signing secret for the HTTP-only session cookie
- `SESSION_COOKIE_NAME` - session cookie name, defaults to `giftshop_session`
- `CORS_ORIGIN` - comma-separated frontend origins allowed to send credentials

### Frontend

From `frontend/`:

```bash
npm install
npm run dev
```

Useful frontend commands:

```bash
npm run build
npm run preview
npm run lint
```

Frontend environment variables are documented in `frontend/.env.example`:

- `VITE_API_BASE_URL` - backend API URL, for example `http://localhost:8080`
- `VITE_USE_MOCK_API` - enables or disables mock API data
- `VITE_USE_REAL_CART_API` - enables or disables the real cart API integration


