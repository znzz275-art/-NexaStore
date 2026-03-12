# ⚡ NexaStore — Complete E-Commerce Website

A full-featured, static e-commerce store with admin dashboard. No server required.

## 📁 File Structure

```
store/
├── index.html          ← Homepage
├── products.html       ← Product listing & search
├── product.html        ← Product detail page
├── cart.html           ← Shopping cart
├── checkout.html       ← Checkout & order placement
├── admin/
│   ├── login.html      ← Admin login
│   ├── dashboard.html  ← Admin dashboard
│   ├── products.html   ← Manage products
│   ├── add-product.html← Add new product
│   ├── edit-product.html← Edit product
│   ├── orders.html     ← View orders
│   ├── categories.html ← Manage categories
│   ├── settings.html   ← Store settings
│   └── admin.js        ← Admin JavaScript
└── assets/
    ├── css/
    │   ├── style.css   ← Store styles
    │   └── admin.css   ← Admin styles
    ├── js/
    │   └── store.js    ← Store JavaScript
    └── data/
        └── products.json ← Default product data
```

## 🚀 Quick Start (GitHub Pages)

### Step 1: Download the files
Download or unzip the `store` folder to your computer.

### Step 2: Create a GitHub account
Go to https://github.com and sign up (free).

### Step 3: Create a new repository
1. Click the **+** button → **New repository**
2. Name it `my-store` (or anything you like)
3. Check **"Add a README file"**
4. Click **Create repository**

### Step 4: Upload the files
1. Open your new repository
2. Click **"uploading an existing file"** link
3. Drag the entire contents of the `store` folder into the upload area
4. Click **Commit changes**

### Step 5: Enable GitHub Pages
1. Go to **Settings** tab in your repository
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Select **main** branch, **/ (root)** folder
5. Click **Save**

### Step 6: Visit your store!
After 1-2 minutes, your store will be live at:
```
https://YOUR-USERNAME.github.io/my-store/
```

---

## 🔐 Admin Dashboard

**URL:** `https://your-site.github.io/my-store/admin/login.html`

**Default credentials:**
- Username: `admin`
- Password: `admin123`

> ⚠️ Change your password in Admin → Settings after first login!

---

## 📦 How to Add Products

### Via Admin Dashboard:
1. Go to `admin/login.html`
2. Login with admin / admin123
3. Click **"Add Product"** in the sidebar
4. Fill in all the details
5. Upload an image or paste an image URL
6. Click **"Add Product"**

### Product fields explained:
| Field | Description |
|-------|-------------|
| Name | Product title displayed to customers |
| Category | Choose from existing categories |
| Price | Selling price in USD |
| Original Price | Old price (shows discount %) |
| Stock | How many units available |
| Badge | Label like "New", "Hot", "Sale" |
| Features | Bullet points on product page |
| Image | Upload file or paste URL |

---

## 🛒 Store Features

- **Homepage** — Hero, featured products, categories, banners
- **Product Listing** — Filter by category, sort by price/rating/date
- **Search** — Real-time product search
- **Product Detail** — Full description, features, reviews, add to cart
- **Cart** — Update quantities, remove items, coupon codes
- **Checkout** — Address form, payment simulation, order confirmation

### Coupon Codes (demo):
| Code | Discount |
|------|----------|
| SAVE10 | 10% off |
| NEXASTORE | 15% off |
| FIRST20 | 20% off |

---

## ⚙️ Customization

### Change store name:
Edit `assets/js/store.js`, find `NexaStore` and replace with your store name.

### Change colors:
Edit `assets/css/style.css`, update the CSS variables at the top:
```css
:root {
  --accent: #7c5cfc;   /* Main purple color */
  --accent2: #a855f7;  /* Secondary purple */
}
```

### Add categories:
Go to Admin → Categories → Add New Category

### Change admin password:
Go to Admin → Settings → Change Credentials

---

## 💾 Data Storage

All data is stored in **localStorage** (the visitor's browser):
- Products (custom ones added via admin)
- Cart items
- Orders
- Categories
- Settings

> **Note:** Each visitor has their own cart and order history. This is normal for static sites without a backend.

---

## 🌐 Alternative Hosting Options

Besides GitHub Pages, you can host on:
- **Netlify** — Drag and drop the folder at netlify.com/drop
- **Vercel** — Connect your GitHub repo
- **Cloudflare Pages** — Fast global CDN
- **Firebase Hosting** — Google's free hosting

All of these are **free** for static sites!

---

## 🛠️ Local Testing

To test locally, you need a simple server (due to the `fetch` for products.json):

**Python (if installed):**
```bash
cd store
python -m http.server 8000
# Open http://localhost:8000
```

**VS Code:** Install "Live Server" extension and click "Go Live"

---

Made with ❤️ — NexaStore Static E-Commerce
