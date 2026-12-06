MINI E-COMMERCE WEB APPLICATION  (ShopEasy)
===========================================
Technology : HTML5, CSS3, Bootstrap 5, Vanilla JavaScript (ES6+), Browser LocalStorage
Backend    : none (all data is stored in the browser's LocalStorage)

HOW TO RUN
  1. Extract the folder.
  2. Open  index.html  in a browser (Chrome recommended; internet is needed for Bootstrap CDN).
     (Optional: VS Code -> right click index.html -> Open with Live Server)

LOGIN DETAILS
  Admin    : admin@shop.com / admin123   (opens admin/dashboard.html)
  Customer : create one from the Signup page

FEATURES
  Customer : signup, login/logout, product listing, search, category filter, sort,
             product details, wishlist, cart (+/-/remove, totals), checkout,
             place order, order tracking (progress bar), order history, About, Contact
  Admin    : statistics, categories CRUD, products CRUD, orders (approve / reject /
             processing / completed), customers list, contact messages

FOLDER STRUCTURE
  index.html, login.html, signup.html, cart.html, checkout.html,
  my-orders.html, wishlist.html, about.html, contact.html
  admin/dashboard.html
  css/style.css
  js/storage.js   LocalStorage helpers, dummy data, navbar, footer, cart helpers
  js/images.js    list of ALL image files used by the site (one place)
  js/shop.js      customer side (auth, home, products, cart, checkout, orders)
  js/admin.js     admin dashboard
  images/products pictures

LOCALSTORAGE KEYS
  users, currentUser, categories, products, cart, wishlist, orders, messages, subscribers

UPDATES (v3 - Premium UI Upgrade)
  - Modern responsive storefront styling, polished navigation and announcement bar
  - Smooth page/card/button animations, hover effects, reduced-motion accessibility
  - Real 15% sale prices on selected built-in products (discount applies in cart, checkout and orders)
  - Admin can set an optional sale price while creating or editing products
  - Back-to-top control, upgraded cards, sale ribbons, pricing and mobile layout

UPDATES (v2)
  - Delivery charges (Rs. 250, free above Rs. 5,000) shown in cart, checkout and orders
  - Payment method at checkout: Cash on Delivery / Bank-JazzCash-Easypaisa (manual)
  - Customers can cancel Pending orders; admin gives a reason when rejecting an order
  - Pakistani mobile number validation, stronger password rule, login lock after 5 failed tries
  - Info pages: Shipping, Returns, FAQ, Privacy, Terms, 404
  - Login remembers the page you wanted (?next=), cart badge hidden when empty, search by name/description/category
  - Admin edits/deletes never get wiped by the demo data; Cancel button while editing
  - Admin login: admin@shop.com / admin123 (not shown on the login page any more)
