# 🧑‍💼 Admin Grocery Mart – Admin App
 
The store-management Android app for a Blinkit-style quick-commerce system. Admins manage product stock, view incoming orders and **update delivery status**, and customers see every change **live** in the User app.
 
This is the **admin app**. It works together with the [**Grocery Mart User App**](https://github.com/JustAaryan/Grocery-Mart-app.git), and both sync in real time through one Firebase backend.
 
[📥 Download APK](https://github.com/JustAaryan/AdminGroceryMartApp/releases) · [🛒 User App Repo](https://github.com/JustAaryan/Grocery-Mart-app.git)
 

 
> ⚠️ **Note on product add/update and product images**
> Firebase Storage now requires the paid Blaze plan, which I haven't activated on my project. Because of this, **adding or updating products (which uploads images) and loading product images are currently disabled** on my hosted backend, and product cards show an "error" placeholder. The screens, forms and logic are fully implemented in the app. Everything built on **Firebase Realtime Database** (login, product listing, order management, status updates, real-time sync with the User app) works. To use the full product flow, connect your own Firebase project with Storage enabled (see [Firebase Setup](#-firebase-setup)).
 
---
 
## ✨ Features
 
- 🔐 **Phone number login** with OTP verification (Firebase Authentication)
- 📋 **Product dashboard**: browse all products with search and category filter chips
- ➕ **Add products**: title, net weight, unit, price, stock quantity, category, type and product images
- ✏️ **Edit and update products** from a quick edit dialog (price, stock, category and more)
- 🗑️ **Full CRUD** operations on the product catalogue
- 📦 **Order management**: every order with its order ID, items, total and status badge
- 🧾 **Order details**: customer address and ordered items
- 🚚 **Update delivery status**: Ordered → Received → Dispatched → Delivered, with a progress tracker
- ❌ **Cancellations in real time**: when a customer cancels, the admin sees it instantly
- 🔄 **Live sync** with the User app: order status, cart activity and stock changes reflect immediately
- 🌗 **Day and night mode** support
 
## 🛠 Tech Stack
 
| Layer          | Technology                                    |
|----------------|-----------------------------------------------|
| Language       | Kotlin                                        |
| UI             | XML layouts, Material Components              |
| Authentication | Firebase Authentication (Phone / OTP)         |
| Database       | Firebase Realtime Database                    |
| File storage   | Firebase Storage (product images)             |
| Image loading  | [Glide]                      |
| Architecture   | [MVVM ]         |
 
## 📸 Screenshots
 
### Login and dashboard
 
<table>
  <tr>
    <td align="center"><img src="assets/login.png" width="200"><br><sub>Admin login</sub></td>
    <td align="center"><img src="assets/home.png" width="200"><br><sub>Product dashboard</sub></td>
  </tr>
</table>
 
### Product management
 
<table>
  <tr>
    <td align="center"><img src="assets/add-product.png" width="200"><br><sub>Add product</sub></td>
    <td align="center"><img src="assets/edit-product.png" width="200"><br><sub>Edit product</sub></td>
  </tr>
</table>
 
### Order management
 
<table>
  <tr>
    <td align="center"><img src="assets/orders.png" width="200"><br><sub>All orders</sub></td>
    <td align="center"><img src="assets/order-details.png" width="200"><br><sub>Order details and change status</sub></td>
  </tr>
</table>
 

### 🌙 Night mode
<table>
  <tr>
    <td align="center"><img src="assets/home-dark.png" width="200"><br><sub>Dashboard (dark)</sub></td>
    <td align="center"><img src="assets/orders-dark.png" width="200"><br><sub>Orders (dark)</sub></td>
  </tr>
</table>

 
## 🏗 How It Works
 
The Admin app and the User app are two separate Android apps that share **one Firebase project**. Realtime Database listeners push changes to both apps instantly.
 
```
┌────────────────┐        ┌──────────────────────────┐        ┌────────────────┐
│    User App    │ ◄────► │  Firebase                │ ◄────► │   Admin App    │
│ browse, order, │        │  • Authentication (OTP)  │        │ stock, orders, │
│ track, cancel  │        │  • Realtime Database     │        │ status updates │
└────────────────┘        │  • Storage (images)      │        └────────────────┘
                          └──────────────────────────┘
```
 
**Example flow:** a customer places an order → it shows up in the Orders tab → the admin opens it and taps **Change Status** → the customer's tracker moves forward in real time.
 
## 🚀 Getting Started
 
### Prerequisites
- Android Studio (latest stable)
- A Firebase account
- Android 8.0+ device or emulator [adjust to your minSdk]
 
### Installation
 
```bash
git clone https://github.com/JustAaryan/AdminGroceryMartApp.git
```
 
Open the project in Android Studio, then set up Firebase below and run the app.
 
Or **install the APK directly** from the [Releases page](https://github.com/JustAaryan/AdminGroceryMartApp/releases).
 
## 🔥 Firebase Setup
 
The `google-services.json` file is intentionally **not** included in this repository, so you must connect your own Firebase project.
 
1. Create a project in the [Firebase Console](https://console.firebase.google.com/). **Use the same project as the [User app](https://github.com/JustAaryan/Grocery-Mart-app/releases)** so both apps share data.
2. **Add an Android app** with this project's package name, then add your debug **SHA-1 and SHA-256** fingerprints (required for phone auth).
3. Download `google-services.json` and place it in the `app/` folder.
4. Enable **Authentication → Phone**. For testing, add a test phone number and code under *Phone → Phone numbers for testing*.
5. Create a **Realtime Database** and set secure rules. Restrict product and order writes to authorised admin accounts.
6. Enable **Storage** for product images. This requires the Blaze plan.
 
## 🧠 Challenges & What I Learned
 
- Built the **admin side of a two-app system** that stays in sync with a customer app in real time.
- Implemented full **CRUD** for products and an order lifecycle with status updates.
- Used **Realtime Database listeners** so orders, cancellations and stock changes appear instantly.
- Learned how **Firebase plan limits** (Storage requires Blaze) affect a deployed project, and documented the limitation openly.
 
## 🔮 Future Improvements
 
- Role-based admin access with restricted database rules
- Sales dashboard and analytics
- Low-stock alerts
- Push notifications for new orders
- Delivery partner assignment
- Migrate UI to Jetpack Compose
 
## 👤 Author
 
**JustAaryan**
[LinkedIn]([LINKEDIN_URL]) · [Email](mailto:[EMAIL]) · [Portfolio]([PORTFOLIO_URL])
 
