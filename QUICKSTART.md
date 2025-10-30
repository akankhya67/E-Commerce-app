# 🚀 Quick Start Guide - VendorMart PWA

## Installation & Setup

### Step 1: Install Dependencies
```powershell
npm install
```

### Step 2: Start Development Server
```powershell
npm run dev
```

The application will start at: **http://localhost:5173**

### Step 3: Login with Demo Accounts

#### Admin Dashboard
- **Email**: `admin@vendormart.com`
- **Password**: `admin123`
- **Access**: Full platform management, analytics, user/vendor oversight

#### Vendor Dashboard
- **Email**: `vendor@vendormart.com`
- **Password**: `vendor123`
- **Access**: Product management, sales analytics, order tracking

#### Customer Account
- **Email**: `customer@example.com`
- **Password**: `customer123`
- **Access**: Shopping, cart, wishlist, checkout

#### Delivery Personnel
- **Email**: `delivery@vendormart.com`
- **Password**: `delivery123`
- **Access**: Delivery tracking (basic)

## 🎯 Features to Explore

### 1. Shopping Experience
- ✅ Browse products on homepage
- ✅ Use search and filters in Products page
- ✅ View product details with image gallery
- ✅ Add to cart with variant selection
- ✅ Add to wishlist
- ✅ Apply coupon codes: `SAVE10`, `WELCOME20`, `FLAT50`
- ✅ Complete checkout (4-step process)

### 2. Vendor Features (Login as vendor)
- ✅ View sales dashboard with charts
- ✅ Manage products (Add/Edit/Delete)
- ✅ Track orders
- ✅ View analytics

### 3. Admin Features (Login as admin)
- ✅ Platform overview with statistics
- ✅ User management
- ✅ Vendor management
- ✅ Product oversight
- ✅ Order management
- ✅ Category/Banner/Coupon management

### 4. PWA Features
- ✅ Toggle dark/light theme (moon/sun icon)
- ✅ Offline support (try disabling network)
- ✅ Install as app (look for install prompt)
- ✅ Fast loading with caching

## 📦 Build Commands

### Development Mode
```powershell
npm run dev
```
- Hot Module Replacement (HMR)
- Source maps
- PWA features enabled

### Production Build
```powershell
npm run build
```
- Optimized bundles
- Code splitting
- Tree shaking
- PWA manifest and service worker

### Preview Production Build
```powershell
npm run preview
```

## 🧪 Testing PWA

### Test Lighthouse Score
1. Build the project: `npm run build`
2. Preview: `npm run preview`
3. Open Chrome DevTools → Lighthouse
4. Run audit (should score >90)

### Test Offline Mode
1. Load the app
2. Open DevTools → Application → Service Workers
3. Check "Offline"
4. Reload - app should still work!

### Test Installation
1. Look for install icon in browser address bar
2. Click to install as desktop/mobile app
3. App opens in standalone window

## 📂 Project Structure Quick Reference

```
src/
├── pages/           # All route pages (lazy loaded)
│   ├── Home/       # Homepage with banners
│   ├── Products/   # Product listing & details
│   ├── Cart/       # Shopping cart
│   ├── Checkout/   # Multi-step checkout
│   ├── Vendor/     # Vendor dashboard
│   └── Admin/      # Admin panel
├── components/     # Reusable UI components
├── store/          # Redux slices
├── api/            # Mock API layer
└── data/           # Mock database (JSON)
```

## 🐛 Troubleshooting

### Port Already in Use
```powershell
# Change port in package.json or:
npm run dev -- --port 3000
```

### Dependencies Not Installing
```powershell
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### PWA Not Working
- Make sure you're on `http://localhost` or `https://`
- Check browser console for service worker errors
- Try clearing cache and hard reload (Ctrl+Shift+R)

## 🎨 Customization Tips

### Change Theme Colors
Edit `src/App.jsx` - look for `createTheme` configuration

### Modify Mock Data
Edit `src/data/mockData.json` to add/modify products, users, etc.

### Add New Routes
1. Create page in `src/pages/`
2. Add lazy import in `src/App.jsx`
3. Add route in `<Routes>` section

## 📱 Mobile Testing

### Using ngrok (for real mobile testing)
```powershell
# Install ngrok
npm install -g ngrok

# Run dev server
npm run dev

# In another terminal
ngrok http 5173
```
Use the ngrok URL on your mobile device!

## 🚀 Deployment

### Deploy to Vercel
```powershell
npm install -g vercel
vercel --prod
```

### Deploy to Netlify
```powershell
npm run build
netlify deploy --prod --dir=dist
```

### Deploy to GitHub Pages
```powershell
npm run build
# Then push dist/ folder to gh-pages branch
```

## ✅ Project Checklist

- [x] Install dependencies
- [x] Start dev server
- [x] Test login with all roles
- [x] Browse products
- [x] Add items to cart
- [x] Complete checkout
- [x] Test vendor dashboard
- [x] Test admin panel
- [x] Toggle dark mode
- [x] Test PWA features
- [x] Build for production
- [x] Run Lighthouse audit

## 📚 Next Steps

1. **Learn the code**: Start with `src/App.jsx` and follow the flow
2. **Customize**: Change theme, add features, modify data
3. **Deploy**: Share your work online
4. **Build backend**: Connect to real API (Node.js, Python, etc.)
5. **Add tests**: Write unit and integration tests
6. **Optimize**: Improve performance and accessibility

## 🆘 Support

- Check `README.md` for detailed documentation
- See `ARCHITECTURE.md` for system design
- Review inline code comments
- Explore the mock API in `src/api/mockApi.js`

---

**Happy Coding! 🎉**

Built with React, Redux, Material-UI, and ❤️
