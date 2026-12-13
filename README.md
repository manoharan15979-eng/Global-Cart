# 🛒 Global Cart – E-Commerce Website

A modern, responsive e-commerce frontend built with React and Vite, inspired by the shopping experiences of Amazon and Flipkart.

Global Cart provides a seamless online shopping interface with product discovery, category browsing, shopping cart management, wishlist functionality, theme switching, and a simulated checkout experience.

The project focuses on delivering a premium UI/UX design using modern frontend technologies and multiple UI component libraries.

---

## 🌟 Features

### 🏠 Homepage
- Modern promotional hero section
- Featured and trending products
- Product category showcase
- Deal of the day section
- Promotional banners
- Brand showcase

### 🛍️ Product Management
- Product listing and product details pages
- Product image gallery
- Product search functionality
- Category-based filtering
- Price range filtering
- Brand filtering
- Rating-based filtering
- Product sorting
- Discount and bestseller badges

### 🛒 Shopping Cart
- Add products to cart
- Remove products from cart
- Increase and decrease product quantity
- Automatic subtotal calculation
- Cart drawer and cart page
- Coupon code interface
- Cart data persistence using LocalStorage

### ❤️ Wishlist
- Add products to wishlist
- Remove products from wishlist
- View saved products
- Wishlist persistence using LocalStorage

### 🎨 Theme Management
- Light theme
- Dark theme
- System theme
- Persistent theme preferences
- Smooth theme transitions

### 📦 Checkout
- Frontend checkout form
- Customer and delivery information
- Order summary
- Form validation
- Simulated order confirmation

### 📊 Admin Dashboard
- Mock sales analytics
- Product statistics
- Revenue overview
- Sales charts
- Product management interface

### 📱 Responsive Design
- Desktop, tablet, and mobile support
- Responsive product grid
- Mobile navigation
- Sticky header
- Smooth animations
- Accessible UI elements

---

## 🎨 Design System

Global Cart uses a premium marketplace-inspired design system.

| Color | Hex Code | Usage |
|---|---|---|
| Midnight Navy | `#101828` | Primary background |
| Marketplace Orange | `#FF9900` | Primary buttons and highlights |
| Commerce Blue | `#2874F0` | Links and active states |
| Cloud White | `#F5F7FA` | Light theme background |

The interface combines clean typography, consistent spacing, rounded cards, subtle shadows, and smooth interactions.

---

## 🛠️ Tech Stack

### Frontend
- React
- Vite
- JavaScript
- HTML5
- CSS3

### UI Libraries
- Tailwind CSS
- shadcn/ui
- Material UI
- Ant Design

### Styling and Animations
- Framer Motion
- CSS Variables
- Responsive CSS

### State Management
- Zustand
- LocalStorage

### Routing
- React Router DOM

### Icons
- Lucide React
- Material UI Icons
Follow these steps to run the project locally.

### 1. Clone the repository

```bash
(https://github.com/manoharan15979-eng/Global-Cart.git)
```

### 2. Navigate to the project directory

```bash
cd Global-Cart
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Open the application

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

---

## 🧪 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the project for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

---

## 💾 Data Storage

This project is frontend-only and does not require a backend server or database.

The application uses:

- Mock product data stored in JavaScript files
- LocalStorage for cart persistence
- LocalStorage for wishlist persistence
- LocalStorage for theme preferences
- Mock data for dashboard analytics
