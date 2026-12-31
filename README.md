# PublicationHub – Book Publication & Catalogue Management Platform

A full-stack web application designed to showcase published books, manage inventory, handle customer enquiries, and support online order processing.

## Project Overview

PublicationHub provides a digital platform for customers to explore books, view publication details and prices, submit enquiries, and place orders.

It also includes an administration interface that allows the publication team to manage books, inventory, customer enquiries, and orders.

## Application Screenshots

### Customer Interface

| Homepage | Featured Sections |
|---|---|
| ![HomePage](screenshots/HomePage.png) | ![Featured Sections](screenshots/Featured%20Sections.png) |

| Book Description | Sorting and Filter |
|---|---|
| ![Book Description](screenshots/Book%20Description.png) | ![Sorting and Filter](screenshots/Sorting%20and%20Filter.png) |

| Out of Stock | Shopping Cart |
|---|---|
| ![Out of Stock](screenshots/Out%20of%20Stock.png) | ![Cart](screenshots/Cart.png) |

### Checkout

![Checkout](screenshots/Checkout.png)

### Administration Interface

| Admin Login | Admin Dashboard |
|---|---|
| ![Admin Login](screenshots/Admin%20Login.png) | ![Admin Dashboard](screenshots/Admin%20Dashboard.png) |

## Key Features

### Customer Interface
- Browse the book catalogue.
- Search and filter books.
- View book details, authors, descriptions, and prices.
- Explore featured publications.
- Add books to cart.
- Submit customer enquiries.
- Checkout and track orders.

### Admin Interface
- Secure administrator login.
- Manage books and publication details.
- Update stock and visibility.
- Manage featured books.
- View and manage customer enquiries.
- Manage orders and payment records.
- Access reports and invoice functionality.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Image Management | Cloudinary |
| Authentication | JWT |
| Payment Integration | Razorpay Test Mode |
| API Communication | Axios |
| Version Control | Git, GitHub |

## Project Architecture

- **Frontend:** Customer-facing catalogue and admin interface.
- **Backend:** REST APIs, authentication, business logic and payment verification.
- **Database:** MySQL for books, users' enquiries, orders and payment records.
- **Cloud Storage:** Cloudinary for book-cover images.

## Security Considerations

- Environment variables for sensitive configuration.
- Protected administrator API routes.
- Server-side validation.
- Payment signature verification.
- Restricted CORS configuration.
- Secure database connection configuration.

## Project Status

Development completed for the current demonstration version. Payment integration is configured for Razorpay Test Mode.

## System Architecture

![PublicationHub Architecture](docs/publicationhub-architecture.png)

## Developer

**Saravana Kumar V T**

- GitHub: https://github.com/saravana-sk07
- LinkedIn: https://www.linkedin.com/in/saravana-kumar-b53a47247
- Portfolio: https://saravanavt.netlify.app/

---

*PublicationHub is a portfolio project demonstrating full-stack web development, database management, API integration, authentication, and administrative workflows.*
