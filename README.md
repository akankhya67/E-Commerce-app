# VendorMart - Multi-Vendor E-Commerce PWA

A modern, frontend-only Progressive Web App (PWA) for a multi-vendor e-commerce platform built with React.js, Redux Toolkit, and Material-UI. This project demonstrates best practices in building scalable, performant web applications with offline capabilities.

## 🚀 Features

### Core Functionality
- ✅ **Progressive Web App** - Installable, offline-capable with service workers
- ✅ **Multi-Role Authentication** - Admin, Vendor, Customer, Delivery Personnel (mock)
- ✅ **Product Discovery** - Advanced filtering, sorting, search, and pagination
- ✅ **Shopping Cart & Wishlist** - Full cart management with coupon support
- ✅ **Multi-Step Checkout** - Address, delivery, payment, and order review
- ✅ **Vendor Dashboard** - Product management, analytics, and order tracking
- ✅ **Admin Panel** - Complete platform management with analytics
- ✅ **Responsive Design** - Mobile-first, works on all device sizes
- ✅ **Dark Mode** - Light/dark theme toggle with persistence

### Technical Features
- ⚡ **Fast Performance** - Code splitting, lazy loading, optimized bundle
- 🎨 **Modern UI** - Material-UI components with custom theming
- 📊 **Charts & Analytics** - Chart.js integration for data visualization
- ✨ **Smooth Animations** - Framer Motion for delightful interactions
- 🔒 **Form Validation** - Formik + Yup for robust form handling
- 💾 **State Management** - Redux Toolkit with persistent localStorage
- 🌐 **Mock API Layer** - Simulated backend with realistic delays

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Framework** | React 18 (functional components + hooks) |
| **Build Tool** | Vite |
| **State Management** | Redux Toolkit |
| **Routing** | React Router v6 |
| **UI Library** | Material-UI (MUI) v5 |
| **Styling** | Emotion (CSS-in-JS) |
| **Forms** | Formik + Yup |
| **Charts** | Chart.js + react-chartjs-2 |
| **Animations** | Framer Motion |
| **PWA** | vite-plugin-pwa + Workbox |

## 📦 Installation

### Prerequisites
- Node.js 16+ and npm/yarn

### Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The app will be available at `http://localhost:5173`

## 🎯 Demo Accounts

Use these credentials to explore different user roles:

| Role | Email | Password |
|------|-------|----------|
| **Admin** | admin@vendormart.com | admin123 |
| **Vendor** | vendor@vendormart.com | vendor123 |
| **Customer** | customer@example.com | customer123 |
| **Delivery** | delivery@vendormart.com | delivery123 |

## 📱 PWA Features

- **Offline Support** - Browse previously loaded pages without internet
- **Installable** - Add to home screen on mobile/desktop
- **Fast Loading** - Cached assets for instant page loads
- **Service Worker** - Automatic updates and background sync
- **Manifest** - Native app-like experience

## 🏗️ Project Structure

```
├── public/
│   ├── manifest.webmanifest    # PWA manifest
│   └── pwa-*.png              # App icons
├── src/
│   ├── api/
│   │   └── mockApi.js         # Mock API layer
│   ├── components/
│   │   ├── Common/            # Reusable components
│   │   ├── Layout/            # Header, Footer, Layout
│   │   └── Product/           # Product-specific components
│   ├── data/
│   │   └── mockData.json      # Mock database
│   ├── pages/
│   │   ├── Admin/             # Admin dashboard pages
│   │   ├── Auth/              # Login, Register, ForgotPassword
│   │   ├── Cart/              # Shopping cart
│   │   ├── Checkout/          # Multi-step checkout
│   │   ├── Home/              # Homepage
│   │   ├── Products/          # Product listing & details
│   │   ├── Profile/           # User profile
│   │   ├── Vendor/            # Vendor dashboard pages
│   │   └── Wishlist/          # Saved items
│   ├── store/
│   │   ├── slices/            # Redux slices
│   │   └── index.js           # Store configuration
│   ├── App.jsx                # Main app component
│   ├── main.jsx               # Entry point
│   └── index.css              # Global styles
├── index.html                 # HTML template
├── vite.config.js             # Vite configuration
└── package.json               # Dependencies
```

## 🔑 Key Features Explained

### 1. Mock API System
All data interactions use `mockApi.js` which simulates:
- Network delays (500ms)
- Authentication responses
- CRUD operations
- Data filtering/sorting
- Error handling

### 2. State Management
Redux Toolkit slices for:
- **authSlice** - User authentication & profile
- **productsSlice** - Product listing, filters, pagination
- **cartSlice** - Cart & wishlist with localStorage persistence
- **vendorSlice** - Vendor-specific data & operations
- **adminSlice** - Admin panel data
- **themeSlice** - Dark/light mode preference

### 3. Form Validation
All forms use Formik + Yup:
- Login/Register validation
- Checkout address validation
- Product creation/editing
- Type-safe validation schemas

### 4. Performance Optimizations
- **Code Splitting** - Lazy-loaded routes
- **Image Optimization** - Proper sizing and lazy loading
- **Bundle Chunking** - Vendor splitting (React, MUI, Redux, Charts)
- **Memoization** - useMemo for expensive computations
- **Service Worker** - Asset caching and offline support

## 🧪 Testing the PWA

### Desktop
1. Run `npm run build && npm run preview`
2. Open Chrome DevTools → Lighthouse
3. Run audit (should score >90 on Performance and PWA)
4. Click install icon in address bar

### Mobile
1. Deploy to Vercel/Netlify (or use ngrok locally)
2. Open on mobile browser
3. Tap "Add to Home Screen"
4. Test offline mode by disabling network

## 📊 Sample Coupons

Try these coupon codes at checkout:
- `SAVE10` - 10% off ($50 minimum)
- `WELCOME20` - 20% off ($100 minimum)
- `FLAT50` - $50 off ($200 minimum)

## 🚢 Deployment

### Build for Production
```bash
npm run build
```

This creates an optimized build in the `dist/` folder.

### Deploy to Vercel
```bash
npm i -g vercel
vercel --prod
```

### Deploy to Netlify
```bash
netlify deploy --prod --dir=dist
```

## 🔧 Configuration

### PWA Settings
Edit `vite.config.js` to customize:
- App icons and splash screens
- Caching strategies
- Offline fallback page
- Service worker behavior

### Theme Customization
Edit `src/App.jsx` theme configuration:
- Primary/secondary colors
- Typography settings
- Component overrides
- Dark mode palette

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run linter |

## 🎨 UI/UX Features

- **Responsive Design** - Works on mobile, tablet, desktop
- **Dark Mode** - Toggle between light/dark themes
- **Smooth Animations** - Framer Motion page transitions
- **Loading States** - Skeletons and spinners
- **Error Boundaries** - Graceful error handling
- **Toast Notifications** - User feedback (can be added)
- **Accessibility** - ARIA labels and keyboard navigation

## 🔐 Security Notes

⚠️ **This is a frontend-only demo**:
- Authentication is simulated (no real JWT validation)
- Data is stored in localStorage (not secure for production)
- No backend API or database
- Payment processing is simulated
- For production, implement proper backend authentication and API

## 📚 Learning Resources

This project demonstrates:
- Modern React patterns (hooks, context, composition)
- Redux Toolkit best practices
- PWA implementation
- Material-UI customization
- Form validation strategies
- Mock API design
- Responsive design principles
- Code organization and architecture

## 🤝 Contributing

This is a demo project. Feel free to:
- Fork and experiment
- Use as a learning resource
- Build upon for real projects
- Report issues or suggest improvements

## 📄 License

MIT License - free to use for personal and commercial projects.

## 🙏 Acknowledgments

- React.js team
- Material-UI team
- Redux Toolkit team
- Chart.js contributors
- All open-source libraries used

---

**Built with ❤️ using React and Modern Web Technologies**

For detailed architecture information, see [ARCHITECTURE.md](./ARCHITECTURE.md)
