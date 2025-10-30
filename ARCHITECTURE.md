# VendorMart - Architecture Documentation

## 🏛️ System Architecture Overview

This document provides a comprehensive overview of the VendorMart PWA architecture, design patterns, data flow, and implementation details.

## 📐 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         Browser                              │
├─────────────────────────────────────────────────────────────┤
│  Service Worker (PWA)                                       │
│  ├─ Cache Management (Workbox)                             │
│  ├─ Offline Support                                         │
│  └─ Background Sync                                         │
├─────────────────────────────────────────────────────────────┤
│  React Application                                          │
│  ├─ React Router (Client-side routing)                     │
│  ├─ Redux Store (State management)                         │
│  ├─ MUI Theme Provider (Styling)                           │
│  └─ Error Boundary (Error handling)                        │
├─────────────────────────────────────────────────────────────┤
│  Pages (Lazy Loaded)                                        │
│  ├─ Home, Products, Cart, Checkout                         │
│  ├─ Vendor Dashboard (Analytics, Products, Orders)         │
│  └─ Admin Panel (Users, Vendors, Products, Orders)         │
├─────────────────────────────────────────────────────────────┤
│  Components Layer                                           │
│  ├─ Layout (Header, Footer)                                │
│  ├─ Common (LoadingSpinner, ErrorBoundary)                 │
│  └─ Product (ProductCard, ProductList)                     │
├─────────────────────────────────────────────────────────────┤
│  Business Logic Layer                                       │
│  ├─ Redux Slices (State + Reducers)                        │
│  ├─ Mock API (Data fetching simulation)                    │
│  └─ Local Storage (Persistence)                            │
├─────────────────────────────────────────────────────────────┤
│  Data Layer                                                 │
│  └─ mockData.json (Simulated database)                     │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Data Flow Architecture

### 1. Component → Action → Reducer → Component

```javascript
// User interaction
onClick={() => dispatch(addToCart(product))}

// Action dispatched to Redux
dispatch({ type: 'cart/addToCart', payload: product })

// Reducer updates state
state.cart.items = [...state.cart.items, product]

// Component re-renders with new state
const { items } = useSelector(state => state.cart)
```

### 2. API Call Flow

```javascript
// Component initiates
useEffect(() => { loadProducts() }, [])

// Mock API called
const response = await mockApi.getProducts(filters)

// Simulated delay (500ms)
await new Promise(resolve => setTimeout(resolve, 500))

// State updated
dispatch(setProducts(response.data))

// UI re-renders
```

## 📦 Module Architecture

### Core Modules

#### 1. **Authentication Module**
**Location**: `src/store/slices/authSlice.js`

**Features**:
- Mock JWT token generation
- Role-based access control (admin, vendor, customer, delivery)
- localStorage persistence
- Login/Register/Logout flows

**State Shape**:
```javascript
{
  user: {
    id: string,
    name: string,
    email: string,
    avatar: string,
    role: 'admin' | 'vendor' | 'customer' | 'delivery'
  },
  token: string,
  isAuthenticated: boolean,
  loading: boolean,
  error: string | null
}
```

#### 2. **Products Module**
**Location**: `src/store/slices/productsSlice.js`

**Features**:
- Product listing with pagination
- Advanced filtering (category, price, rating, brand)
- Sorting (price, rating, newest)
- Product comparison
- Search functionality

**State Shape**:
```javascript
{
  items: Product[],
  filters: {
    category: string,
    brand: string,
    priceRange: [number, number],
    rating: number,
    searchQuery: string
  },
  sort: 'featured' | 'price-low' | 'price-high' | 'newest' | 'rating',
  pagination: {
    page: number,
    limit: number,
    total: number
  },
  selectedProduct: Product | null,
  compareList: Product[],
  loading: boolean,
  error: string | null
}
```

#### 3. **Cart & Wishlist Module**
**Location**: `src/store/slices/cartSlice.js`

**Features**:
- Add/remove items
- Quantity management
- Variant selection
- Coupon application
- Wishlist management
- Move wishlist to cart
- localStorage persistence

**State Shape**:
```javascript
{
  items: CartItem[],
  wishlist: WishlistItem[],
  coupon: string | null,
  discount: number
}

// CartItem
{
  id: string,
  name: string,
  price: number,
  image: string,
  quantity: number,
  selectedVariant: string,
  vendorName: string
}
```

#### 4. **Vendor Module**
**Location**: `src/store/slices/vendorSlice.js`

**Features**:
- Vendor profile management
- Product CRUD operations
- Order management
- Sales analytics
- Payout tracking

**State Shape**:
```javascript
{
  vendorInfo: Vendor | null,
  products: Product[],
  orders: Order[],
  analytics: {
    totalRevenue: number,
    totalOrders: number,
    totalProducts: number,
    pendingOrders: number,
    monthlyRevenue: { month: string, revenue: number }[],
    topProducts: Product[]
  },
  payouts: Payout[],
  loading: boolean,
  error: string | null
}
```

#### 5. **Admin Module**
**Location**: `src/store/slices/adminSlice.js`

**Features**:
- Platform statistics
- User management
- Vendor approval/management
- Product oversight
- Order management
- Category/banner/coupon management
- Platform settings

**State Shape**:
```javascript
{
  stats: {
    totalRevenue: number,
    totalOrders: number,
    totalUsers: number,
    totalVendors: number,
    monthlyRevenue: ChartData[],
    topCategories: CategorySales[]
  },
  users: User[],
  vendors: Vendor[],
  products: Product[],
  orders: Order[],
  categories: Category[],
  banners: Banner[],
  coupons: Coupon[],
  settings: Settings | null,
  loading: boolean,
  error: string | null
}
```

## 🎨 UI Component Architecture

### Component Hierarchy

```
App
├── ThemeProvider
│   ├── CssBaseline
│   └── ErrorBoundary
│       └── Suspense (with LoadingSpinner)
│           └── Router
│               └── Routes
│                   ├── Layout
│                   │   ├── Header
│                   │   ├── Outlet (Page content)
│                   │   └── Footer
│                   └── ProtectedRoute (for auth-required routes)
```

### Design Patterns Used

#### 1. **Container/Presentational Pattern**
- **Container**: Pages (handle logic, API calls, state)
- **Presentational**: Components (receive props, render UI)

#### 2. **Compound Components**
```javascript
// ProductCard is self-contained
<ProductCard product={product} />

// But composed of smaller parts internally
<Card>
  <CardMedia />
  <CardContent />
  <CardActions />
</Card>
```

#### 3. **Custom Hooks** (Can be added)
```javascript
// Example: useProducts hook
const useProducts = () => {
  const dispatch = useDispatch()
  const products = useSelector(state => state.products)
  
  const loadProducts = (filters) => {
    // Implementation
  }
  
  return { products, loadProducts }
}
```

#### 4. **Higher-Order Components**
```javascript
// ProtectedRoute wraps routes with auth check
<ProtectedRoute allowedRoles={['admin']}>
  <AdminDashboard />
</ProtectedRoute>
```

## 🗄️ Data Models

### Product Model
```typescript
interface Product {
  id: string
  name: string
  slug: string
  description: string
  price: number
  originalPrice: number
  discount: number
  category: string
  brand: string
  vendorId: string
  vendorName: string
  rating: number
  reviews: number
  stock: number
  images: string[]
  variants: {
    type: 'color' | 'size' | 'storage'
    options: string[]
  }[]
  features: string[]
  specifications: Record<string, string>
}
```

### User Model
```typescript
interface User {
  id: string
  email: string
  password: string // Only in mockData, never exposed to frontend
  role: 'admin' | 'vendor' | 'customer' | 'delivery'
  name: string
  avatar: string
  vendorId?: string // Only for vendor role
}
```

### Order Model
```typescript
interface Order {
  id: string
  userId: string
  items: {
    productId: string
    quantity: number
    price: number
  }[]
  total: number
  status: 'pending' | 'processing' | 'shipped' | 'delivered' | 'cancelled'
  shippingAddress: {
    name: string
    street: string
    city: string
    state: string
    zip: string
    phone: string
  }
  deliveryMethod: 'standard' | 'express'
  paymentMethod: 'card' | 'paypal' | 'cod'
  createdAt: string
  deliveredAt?: string
}
```

## 🔌 Mock API Design

### API Structure
```javascript
// All APIs follow this pattern
mockApi.{resource}.{action}(params)

// Examples:
await mockApi.login(email, password)
await mockApi.getProducts(filters)
await mockApi.createOrder(orderData)
```

### Response Format
```javascript
// Success response
{
  success: true,
  data: { /* resource data */ }
}

// Error response
{
  success: false,
  error: 'Error message'
}
```

### Simulated Latency
All API calls include a 500ms delay to simulate network latency:
```javascript
const delay = (ms = 500) => new Promise(resolve => setTimeout(resolve, ms))
```

## 🎯 Routing Architecture

### Route Structure
```javascript
// Public routes
/ → Home
/products → Products listing
/products/:slug → Product details
/cart → Shopping cart
/wishlist → Wishlist

// Auth routes
/login → Login page
/register → Registration
/forgot-password → Password reset

// Customer routes (protected)
/profile → User profile
/checkout → Checkout flow
/order-confirmation/:orderId → Order success

// Vendor routes (protected, vendor only)
/vendor → Vendor dashboard
/vendor/products → Product management
/vendor/orders → Order management
/vendor/analytics → Sales analytics

// Admin routes (protected, admin only)
/admin → Admin dashboard
/admin/users → User management
/admin/vendors → Vendor management
/admin/products → Product oversight
/admin/orders → Order management
/admin/categories → Category management
/admin/banners → Banner management
/admin/coupons → Coupon management
/admin/settings → Platform settings
```

### Code Splitting
All routes are lazy-loaded:
```javascript
const Home = lazy(() => import('./pages/Home/Home'))
const Products = lazy(() => import('./pages/Products/Products'))
// etc.
```

## 🎨 Theming Architecture

### Theme Configuration
```javascript
const theme = createTheme({
  palette: {
    mode: themeMode, // 'light' | 'dark'
    primary: { main: '#1976d2' },
    secondary: { main: '#9c27b0' }
  },
  typography: {
    fontFamily: ['-apple-system', 'Roboto', 'Arial'].join(','),
    h1: { fontWeight: 700 }
  },
  shape: { borderRadius: 8 },
  components: {
    MuiButton: {
      styleOverrides: {
        root: { textTransform: 'none' }
      }
    }
  }
})
```

### Dark Mode Implementation
- Stored in localStorage: `themeMode`
- Redux slice: `themeSlice`
- Toggle in Header component
- Automatic persistence

## 📱 PWA Architecture

### Manifest Configuration
```json
{
  "name": "Multi-Vendor E-Commerce PWA",
  "short_name": "VendorMart",
  "display": "standalone",
  "theme_color": "#1976d2",
  "background_color": "#ffffff",
  "icons": [...],
  "start_url": "/"
}
```

### Service Worker Strategy
**Generated by vite-plugin-pwa**

- **Precaching**: All build assets
- **Runtime Caching**:
  - Google Fonts: CacheFirst
  - Images: CacheFirst (30-day expiration)
- **Offline Fallback**: Previously visited pages

### Caching Strategy
```javascript
workbox: {
  globPatterns: ['**/*.{js,css,html,ico,png,svg}'],
  runtimeCaching: [
    {
      urlPattern: /\.(?:png|jpg|jpeg|svg)$/,
      handler: 'CacheFirst',
      options: {
        cacheName: 'images-cache',
        expiration: {
          maxEntries: 60,
          maxAgeSeconds: 30 * 24 * 60 * 60 // 30 days
        }
      }
    }
  ]
}
```

## 🚀 Performance Optimizations

### 1. Code Splitting
- Route-based splitting (React.lazy)
- Vendor chunking (React, MUI, Redux, Charts separated)

### 2. Image Optimization
- WebP format where possible
- Lazy loading with native `loading="lazy"`
- Proper sizing (no oversized images)

### 3. Bundle Optimization
```javascript
// vite.config.js
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        'react-vendor': ['react', 'react-dom', 'react-router-dom'],
        'mui-vendor': ['@mui/material', '@mui/icons-material'],
        'redux-vendor': ['@reduxjs/toolkit', 'react-redux'],
        'charts-vendor': ['chart.js', 'react-chartjs-2']
      }
    }
  }
}
```

### 4. Memoization
- `useMemo` for expensive theme calculations
- `React.memo` for static components (can be added)

## 🔒 Security Considerations

### Current Implementation (Demo)
⚠️ **Not production-ready**:
- Mock authentication (no real backend)
- localStorage for tokens (insecure)
- No CSRF protection
- No rate limiting
- Client-side only validation

### Production Recommendations
```javascript
// Use secure HTTP-only cookies
// Implement proper JWT validation
// Add CSRF tokens
// Use environment variables for secrets
// Implement proper backend API
// Add request rate limiting
// Use HTTPS only
// Implement proper session management
```

## 📊 Analytics & Monitoring

### Chart.js Integration
```javascript
// Used in Vendor and Admin dashboards
<Line data={revenueData} options={chartOptions} />
<Doughnut data={categoryData} />
<Bar data={salesData} />
```

### Data Visualization
- **Line Charts**: Monthly revenue trends
- **Doughnut Charts**: Category distribution
- **Bar Charts**: Sales comparisons

## 🧪 Testing Strategy (Recommended)

```javascript
// Unit Tests (Jest + React Testing Library)
- Redux reducers
- Utility functions
- Component rendering

// Integration Tests
- User flows (add to cart → checkout)
- Form submissions
- API interactions

// E2E Tests (Playwright/Cypress)
- Complete purchase flow
- Admin operations
- PWA functionality
```

## 🔧 Build & Deployment

### Development
```bash
npm run dev  # Vite dev server with HMR
```

### Production Build
```bash
npm run build  # Optimized build in dist/
```

### Build Output
```
dist/
├── assets/
│   ├── index-[hash].js      # Main bundle
│   ├── react-vendor-[hash].js
│   ├── mui-vendor-[hash].js
│   └── [component]-[hash].js
├── manifest.webmanifest
├── sw.js                     # Service worker
└── index.html
```

## 📈 Scalability Considerations

### Current Limitations
- In-memory data (no real database)
- Client-side only (no backend)
- Mock API (not RESTful)

### Scaling to Production
```javascript
// 1. Backend API
- RESTful or GraphQL API
- Database (PostgreSQL, MongoDB)
- Authentication server
- File storage (S3, Cloudinary)

// 2. State Management
- Consider React Query for server state
- Keep Redux for UI state only

// 3. Real-time Features
- WebSockets for live updates
- Server-Sent Events for notifications

// 4. Microservices (optional)
- User service
- Product service
- Order service
- Payment service
```

## 🎓 Learning Outcomes

This architecture demonstrates:
1. ✅ Modern React patterns
2. ✅ State management with Redux Toolkit
3. ✅ Progressive Web App implementation
4. ✅ Mock API design
5. ✅ Material-UI customization
6. ✅ Responsive design
7. ✅ Code organization
8. ✅ Performance optimization
9. ✅ Routing strategies
10. ✅ Form validation patterns

---

**For implementation details, see the source code and inline comments.**

**For usage instructions, see [README.md](./README.md)**
