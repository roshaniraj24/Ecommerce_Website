🛒 E-Commerce Web Application

A full-stack E-Commerce web application with user authentication, product management, and cart system. The app allows users to sign up, log in, browse products with images and prices (₹), and manage their cart. Cart items persist even after logout, making the shopping experience seamless.

🚀 Features
🔐 Authentication

User Signup and Login using JWT authentication.

Passwords securely hashed with bcrypt.

📦 Product Management

CRUD APIs for products (Create, Read, Update, Delete).

Product listing with images, categories, and price in ₹ (Indian Rupees).

Filters by category, price range, and search.

🛍️ Cart System

Add to cart, update quantity, remove from cart.

Cart items persist after logout (stored in DB per user).

Guest users can add items to cart (local storage).

🎨 Frontend (React.js + Tailwind + Framer Motion)

Attractive, animated Login & Signup pages.

Responsive product listing with smooth animations.

Cart page with add/remove functionality.

Modern UI with Tailwind CSS.

🛠️ Tech Stack

Backend:

Node.js, Express.js

MongoDB, Mongoose

JWT Authentication

Frontend:

React.js

Tailwind CSS

Framer Motion (animations)

Axios (API requests)

React Router

⚙️ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

2️⃣ Backend Setup
cd backend
npm install


Create a .env file in backend:

MONGO_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_secret_key
PORT=5000


Run backend:

npm run dev

3️⃣ Frontend Setup
cd frontend
npm install
npm start

📸 Screenshots (Optional)

Animated Login Page

Signup Page

Product Listing with ₹ Prices

Cart Page

🌟 Future Enhancements

Admin panel for managing products.

Order history & checkout flow.

Payment gateway integration (Razorpay/Stripe).

Wishlist feature.

👩‍💻 Author

Developed by Roshani Kumari ✨
