# Integrated Online Store with POS and Accounting System

## Overview

An integrated e-commerce platform combining online store functionality with point-of-sale (POS) and accounting systems. The application features mobile-first design with AliExpress-like interface and native app experience.

### Core Features
- **Online Store**: Customer-facing e-commerce platform
- **Point of Sale (POS)**: In-store transaction management
- **Accounting Integration**: Financial management and reporting
- **Mobile-First Design**: Optimized for mobile devices with native app feel
- **Admin Dashboard**: Unified management interface

### Target Users
- **Customers**: Online shoppers using mobile and web
- **Store Staff**: Using POS for in-store transactions
- **Store Managers**: Managing inventory and operations
- **Accountants**: Financial reporting and management

## Technology Stack & Dependencies

### Frontend Architecture
- **Framework**: React Native Web / Next.js (unified codebase)
- **UI Components**: Custom component library with AliExpress-inspired design
- **State Management**: Redux Toolkit with RTK Query
- **Styling**: Tailwind CSS with custom design tokens
- **Icons**: React Native Vector Icons
- **Navigation**: React Navigation (mobile) / Next.js Router (web)

### Backend Architecture
- **API Framework**: Node.js with Express.js (Mock API for development)
- **Database**: Local Storage / IndexedDB for development
- **Authentication**: JWT with refresh tokens (stored in localStorage)
- **File Storage**: Local file system / browser storage
- **Payment Processing**: Mock payment integration for development
- **Real-time**: Local state updates (no real-time needed for development)

### Mobile Development
- **Primary**: React Native (iOS/Android)
- **Web**: Progressive Web App (PWA) support
- **Deployment**: Expo for development, native builds for production

## Architecture

### System Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile App - React Native]
        B[Web App - Next.js]
        C[POS Terminal - React Native]
    end
    
    subgraph "API Gateway"
        D[Express.js Server]
        E[Authentication Middleware]
        F[Rate Limiting]
    end
    
    subgraph "Business Logic"
        G[Store Service]
        H[POS Service]
        I[Accounting Service]
        J[User Service]
        K[Inventory Service]
        L[Payment Service]
    end
    
    subgraph "Data Layer"
        M[Local Storage / IndexedDB]
        N[Browser Cache]
        O[Local File Storage]
    end
    
    subgraph "External Services"
        P[Payment Gateway]
        Q[Email Service]
        R[SMS Service]
        S[Analytics]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I
    F --> J
    F --> K
    F --> L
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M
    G --> N
    H --> N
    I --> N
    L --> P
    J --> Q
    J --> R
    D --> S
```

### Component Architecture

#### Mobile App Component Hierarchy

```mermaid
graph TD
    A[App Root] --> B[Auth Navigator]
    A --> C[Main Navigator]
    
    B --> D[Login Screen]
    B --> E[Register Screen]
    B --> F[Forgot Password Screen]
    
    C --> G[Tab Navigator]
    
    G --> H[Home Stack]
    G --> I[Categories Stack]
    G --> J[Search Stack]
    G --> K[Cart Stack]
    G --> L[Profile Stack]
    
    H --> M[HomeScreen]
    H --> N[ProductDetailScreen]
    H --> O[FlashSaleScreen]
    
    I --> P[CategoriesScreen]
    I --> Q[CategoryProductsScreen]
    I --> R[FilterScreen]
    
    J --> S[SearchScreen]
    J --> T[SearchResultsScreen]
    
    K --> U[CartScreen]
    K --> V[CheckoutScreen]
    K --> W[PaymentScreen]
    
    L --> X[ProfileScreen]
    L --> Y[OrderHistoryScreen]
    L --> Z[SettingsScreen]
```

#### Component Library Structure

| Component Category | Components | Purpose |
|-------------------|------------|---------|
| **Navigation** | TabBar, Header, Drawer | App navigation structure |
| **Layout** | Container, Grid, Flex, SafeArea | Screen layout components |
| **Product Display** | ProductCard, ProductGrid, ProductCarousel | Product presentation |
| **Input** | SearchBar, FilterChips, FormInput | User input handling |
| **Actions** | Button, FloatingButton, SwipeActions | User interactions |
| **Feedback** | Loading, Toast, Modal, Alert | User feedback |
| **Data Display** | List, Card, Badge, Price | Information presentation |

## API Endpoints Reference

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login` | User login | No |
| POST | `/api/auth/register` | User registration | No |
| POST | `/api/auth/refresh` | Refresh JWT token | No |
| POST | `/api/auth/logout` | User logout | Yes |
| POST | `/api/auth/forgot-password` | Password reset request | No |

### Store Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/products` | Get products with filters | No |
| GET | `/api/products/:id` | Get product details | No |
| GET | `/api/categories` | Get all categories | No |
| POST | `/api/cart` | Add item to cart | Yes |
| GET | `/api/cart` | Get user cart | Yes |
| POST | `/api/orders` | Create new order | Yes |
| GET | `/api/orders` | Get user orders | Yes |

### POS Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/pos/transactions` | Create POS transaction | Yes (Staff) |
| GET | `/api/pos/transactions` | Get POS transactions | Yes (Staff) |
| POST | `/api/pos/refunds` | Process refund | Yes (Staff) |
| GET | `/api/pos/daily-summary` | Get daily sales summary | Yes (Manager) |

### Accounting Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/accounting/revenue` | Get revenue reports | Yes (Admin) |
| GET | `/api/accounting/expenses` | Get expense reports | Yes (Admin) |
| GET | `/api/accounting/profit-loss` | Get P&L statement | Yes (Admin) |
| POST | `/api/accounting/expenses` | Record expense | Yes (Admin) |

### Request/Response Schema Examples

#### Product Schema
```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "price": "number",
  "discountPrice": "number|null",
  "currency": "string",
  "images": ["string"],
  "category": {
    "id": "string",
    "name": "string"
  },
  "variants": [
    {
      "id": "string",
      "name": "string",
      "options": ["string"]
    }
  ],
  "stock": "number",
  "rating": "number",
  "reviewCount": "number"
}
```

#### Order Schema
```json
{
  "id": "string",
  "userId": "string",
  "items": [
    {
      "productId": "string",
      "variantId": "string|null",
      "quantity": "number",
      "price": "number"
    }
  ],
  "totalAmount": "number",
  "status": "pending|processing|shipped|delivered|cancelled",
  "shippingAddress": {
    "street": "string",
    "city": "string",
    "state": "string",
    "zipCode": "string",
    "country": "string"
  },
  "paymentMethod": "string",
  "createdAt": "string",
  "updatedAt": "string"
}
```

## Data Models & ORM Mapping

#### Local Storage Service Implementation
```typescript
class LocalStorageService {
  // Generic methods for data operations
  static get<T>(key: string): T[] {
    const data = localStorage.getItem(key);
    return data ? JSON.parse(data) : [];
  }

  static set<T>(key: string, data: T[]): void {
    localStorage.setItem(key, JSON.stringify(data));
  }

  static add<T extends { id: string }>(key: string, item: T): T {
    const items = this.get<T>(key);
    const newItem = { ...item, id: this.generateId() };
    items.push(newItem);
    this.set(key, items);
    return newItem;
  }

  static update<T extends { id: string }>(key: string, id: string, updates: Partial<T>): T | null {
    const items = this.get<T>(key);
    const index = items.findIndex(item => item.id === id);
    if (index === -1) return null;
    
    items[index] = { ...items[index], ...updates, updatedAt: new Date().toISOString() };
    this.set(key, items);
    return items[index];
  }

  static delete(key: string, id: string): boolean {
    const items = this.get(key);
    const filteredItems = items.filter(item => item.id !== id);
    if (filteredItems.length === items.length) return false;
    
    this.set(key, filteredItems);
    return true;
  }

  static findById<T extends { id: string }>(key: string, id: string): T | null {
    const items = this.get<T>(key);
    return items.find(item => item.id === id) || null;
  }

  static findBy<T>(key: string, predicate: (item: T) => boolean): T[] {
    const items = this.get<T>(key);
    return items.filter(predicate);
  }

  private static generateId(): string {
    return Math.random().toString(36).substr(2, 9) + Date.now().toString(36);
  }
}
```

#### Data Keys for Local Storage
```typescript
const STORAGE_KEYS = {
  USERS: 'users',
  PRODUCTS: 'products',
  CATEGORIES: 'categories',
  ORDERS: 'orders',
  CART_ITEMS: 'cartItems',
  TRANSACTIONS: 'transactions',
  ACCOUNTING_ENTRIES: 'accountingEntries',
  REVIEWS: 'reviews',
  AUTH_TOKEN: 'authToken',
  CURRENT_USER: 'currentUser',
} as const;
```

### Local Storage Data Models

#### User Data Structure
```typescript
interface User {
  id: string;
  email: string;
  password: string; // In development only, hash in production
  firstName: string;
  lastName: string;
  phone?: string;
  role: 'CUSTOMER' | 'STAFF' | 'MANAGER' | 'ADMIN';
  addresses: Address[];
  createdAt: string;
  updatedAt: string;
}

// Stored in localStorage as 'users' array
const users: User[] = JSON.parse(localStorage.getItem('users') || '[]');
```

#### Product Data Structure
```typescript
interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  discountPrice?: number;
  categoryId: string;
  images: string[];
  stock: number;
  rating: number;
  reviewCount: number;
  variants: ProductVariant[];
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
}

// Stored in localStorage as 'products' array
const products: Product[] = JSON.parse(localStorage.getItem('products') || '[]');
```

## Business Logic Layer

### Mock API Implementation

#### Mock API Service
```typescript
class MockApiService {
  // Simulate API delay
  private static delay(ms: number = 500): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  // Products API
  static async getProducts(params?: { page?: number; limit?: number; category?: string }): Promise<{ data: Product[]; total: number }> {
    await this.delay();
    const products = LocalStorageService.get<Product>('products');
    
    let filteredProducts = products;
    if (params?.category) {
      filteredProducts = products.filter(p => p.categoryId === params.category);
    }
    
    const page = params?.page || 1;
    const limit = params?.limit || 10;
    const start = (page - 1) * limit;
    const paginatedProducts = filteredProducts.slice(start, start + limit);
    
    return {
      data: paginatedProducts,
      total: filteredProducts.length
    };
  }

  static async getProduct(id: string): Promise<Product | null> {
    await this.delay();
    return LocalStorageService.findById<Product>('products', id);
  }

  // Orders API
  static async createOrder(orderData: Omit<Order, 'id' | 'createdAt' | 'updatedAt'>): Promise<Order> {
    await this.delay();
    const order: Order = {
      ...orderData,
      id: '',
      status: 'pending',
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };
    return LocalStorageService.add('orders', order);
  }

  // Authentication API
  static async login(email: string, password: string): Promise<{ user: User; token: string } | null> {
    await this.delay();
    const users = LocalStorageService.get<User>('users');
    const user = users.find(u => u.email === email && u.password === password);
    
    if (!user) return null;
    
    const token = btoa(JSON.stringify({ userId: user.id, exp: Date.now() + 24 * 60 * 60 * 1000 }));
    localStorage.setItem('authToken', token);
    localStorage.setItem('currentUser', JSON.stringify(user));
    
    return { user, token };
  }

  static async register(userData: Omit<User, 'id' | 'createdAt' | 'updatedAt'>): Promise<User> {
    await this.delay();
    const user: User = {
      ...userData,
      id: '',
      role: 'CUSTOMER',
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };
    return LocalStorageService.add('users', user);
  }
}
```

### Store Management Architecture (Local Development)

#### Sample Data Initialization
```typescript
class DataInitializer {
  static initializeData(): void {
    // Initialize categories if not exists
    const categories = LocalStorageService.get('categories');
    if (categories.length === 0) {
      const sampleCategories = [
        { id: '1', name: 'Electronics', slug: 'electronics', description: 'Electronic devices', imageUrl: '/images/electronics.jpg', parentId: null, sortOrder: 1, isActive: true },
        { id: '2', name: 'Fashion', slug: 'fashion', description: 'Clothing and accessories', imageUrl: '/images/fashion.jpg', parentId: null, sortOrder: 2, isActive: true },
        { id: '3', name: 'Home & Garden', slug: 'home-garden', description: 'Home and garden items', imageUrl: '/images/home.jpg', parentId: null, sortOrder: 3, isActive: true },
      ];
      LocalStorageService.set('categories', sampleCategories);
    }

    // Initialize products if not exists
    const products = LocalStorageService.get('products');
    if (products.length === 0) {
      const sampleProducts = [
        {
          id: '1',
          name: 'Smartphone X1',
          description: 'Latest smartphone with advanced features',
          price: 699.99,
          discountPrice: 599.99,
          categoryId: '1',
          images: ['/images/phone1.jpg', '/images/phone1-2.jpg'],
          stock: 50,
          rating: 4.5,
          reviewCount: 125,
          variants: [
            { id: '1', name: 'Color', options: ['Black', 'White', 'Blue'] },
            { id: '2', name: 'Storage', options: ['128GB', '256GB', '512GB'] }
          ],
          isActive: true,
          createdAt: new Date().toISOString(),
          updatedAt: new Date().toISOString()
        },
        // Add more sample products...
      ];
      LocalStorageService.set('products', sampleProducts);
    }

    // Initialize admin user if not exists
    const users = LocalStorageService.get('users');
    const adminExists = users.some(u => u.role === 'ADMIN');
    if (!adminExists) {
      const adminUser = {
        id: '',
        email: 'admin@store.com',
        password: 'admin123', // In development only
        firstName: 'Admin',
        lastName: 'User',
        phone: '+1234567890',
        role: 'ADMIN' as const,
        addresses: [],
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString()
      };
      LocalStorageService.add('users', adminUser);
    }
  }
}

// Initialize data on app start
DataInitializer.initializeData();
```

```mermaid
flowchart TD
    A[Admin Upload Product] --> B[Validate Product Data]
    B --> C[Process Images]
    C --> D[Save to Database]
    D --> E[Update Search Index]
    E --> F[Notify Cache Invalidation]
    F --> G[Product Live on Store]
    
    H[Customer View Product] --> I[Check Cache]
    I --> J{Cache Hit?}
    J -->|Yes| K[Return Cached Data]
    J -->|No| L[Query Database]
    L --> M[Update Cache]
    M --> K
```

#### Order Processing Flow

```mermaid
stateDiagram-v2
    [*] --> Pending: Customer places order
    Pending --> Processing: Payment confirmed
    Pending --> Cancelled: Payment failed/cancelled
    Processing --> Shipped: Items dispatched
    Processing --> Cancelled: Out of stock/issues
    Shipped --> Delivered: Customer receives order
    Shipped --> Returned: Customer returns
    Delivered --> Completed: Return period expires
    Returned --> Refunded: Refund processed
    Cancelled --> [*]
    Completed --> [*]
    Refunded --> [*]
```

### POS System Architecture

#### POS Transaction Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Staff
    participant P as POS Terminal
    participant I as Inventory System
    participant A as Accounting System
    
    C->>S: Present items for purchase
    S->>P: Scan/Enter items
    P->>I: Check inventory
    I->>P: Confirm availability
    P->>S: Display total
    S->>C: Request payment
    C->>S: Provide payment
    S->>P: Process payment
    P->>A: Record transaction
    A->>P: Confirm recording
    P->>I: Update inventory
    P->>S: Print receipt
    S->>C: Provide receipt
```

#### POS Features

| Feature | Description | Implementation |
|---------|-------------|----------------|
| **Barcode Scanning** | Quick product identification | Camera API integration |
| **Cash Management** | Cash drawer control | Hardware integration |
| **Receipt Printing** | Transaction receipts | Thermal printer support |
| **Offline Mode** | Work without internet | Local storage with sync |
| **Staff Management** | Role-based access | JWT with role validation |
| **Daily Reports** | Sales summaries | Real-time aggregation |

### Accounting Integration Architecture

#### Financial Data Flow

```mermaid
graph LR
    A[Online Orders] --> E[Accounting Engine]
    B[POS Sales] --> E
    C[Refunds] --> E
    D[Expenses] --> E
    
    E --> F[Revenue Tracking]
    E --> G[Expense Tracking]
    E --> H[Profit/Loss Calculation]
    E --> I[Tax Reporting]
    
    F --> J[Financial Reports]
    G --> J
    H --> J
    I --> J
```

#### Accounting Features

| Feature | Description | Data Source |
|---------|-------------|-------------|
| **Revenue Tracking** | Track all income sources | Orders + POS transactions |
| **Expense Management** | Record business expenses | Manual entry + integrations |
| **Profit/Loss Reports** | Financial performance | Revenue - Expenses |
| **Tax Reporting** | Tax calculation and reports | All transactions |
| **Cash Flow** | Money in/out tracking | All financial movements |
| **Inventory Valuation** | Stock value calculation | Product costs + quantities |

## Routing & Navigation

### Mobile App Navigation Structure

```mermaid
graph TD
    A[App Launch] --> B{User Authenticated?}
    B -->|No| C[Auth Stack]
    B -->|Yes| D[Main Tab Navigator]
    
    C --> E[Login]
    C --> F[Register]
    C --> G[Forgot Password]
    
    D --> H[Home Tab]
    D --> I[Categories Tab]
    D --> J[Search Tab]
    D --> K[Cart Tab]
    D --> L[Profile Tab]
    
    H --> M[Product Details Modal]
    I --> N[Category Products]
    J --> O[Search Results]
    K --> P[Checkout Stack]
    L --> Q[Order History]
    
    P --> R[Shipping Info]
    P --> S[Payment Method]
    P --> T[Order Confirmation]
```

### Navigation Configuration

#### Tab Navigator Setup
```typescript
const TabNavigator = createBottomTabNavigator({
  Home: {
    screen: HomeStack,
    navigationOptions: {
      tabBarIcon: ({ color, size }) => (
        <Icon name="home" color={color} size={size} />
      ),
    },
  },
  Categories: {
    screen: CategoriesStack,
    navigationOptions: {
      tabBarIcon: ({ color, size }) => (
        <Icon name="grid" color={color} size={size} />
      ),
    },
  },
  Search: {
    screen: SearchStack,
    navigationOptions: {
      tabBarIcon: ({ color, size }) => (
        <Icon name="search" color={color} size={size} />
      ),
    },
  },
  Cart: {
    screen: CartStack,
    navigationOptions: {
      tabBarIcon: ({ color, size }) => (
        <Icon name="shopping-cart" color={color} size={size} />
      ),
      tabBarBadge: cartItemCount,
    },
  },
  Profile: {
    screen: ProfileStack,
    navigationOptions: {
      tabBarIcon: ({ color, size }) => (
        <Icon name="user" color={color} size={size} />
      ),
    },
  },
});
```

## Styling Strategy

### Design System Foundation

#### Color Palette (AliExpress-inspired)
```typescript
const colors = {
  primary: {
    50: '#fff1f2',
    100: '#ffe4e6',
    500: '#ef4444', // Main brand red
    600: '#dc2626',
    700: '#b91c1c',
  },
  secondary: {
    50: '#fef2f2',
    500: '#f97316', // Orange accent
    600: '#ea580c',
  },
  neutral: {
    50: '#f9fafb',
    100: '#f3f4f6',
    200: '#e5e7eb',
    300: '#d1d5db',
    400: '#9ca3af',
    500: '#6b7280',
    600: '#4b5563',
    700: '#374151',
    800: '#1f2937',
    900: '#111827',
  },
  success: '#10b981',
  warning: '#f59e0b',
  error: '#ef4444',
  info: '#3b82f6',
};
```

#### Typography Scale
```typescript
const typography = {
  fontFamily: {
    regular: 'Inter-Regular',
    medium: 'Inter-Medium',
    semibold: 'Inter-SemiBold',
    bold: 'Inter-Bold',
  },
  fontSize: {
    xs: 12,
    sm: 14,
    base: 16,
    lg: 18,
    xl: 20,
    '2xl': 24,
    '3xl': 30,
    '4xl': 36,
  },
  lineHeight: {
    tight: 1.25,
    normal: 1.5,
    relaxed: 1.75,
  },
};
```

#### Spacing System
```typescript
const spacing = {
  0: 0,
  1: 4,
  2: 8,
  3: 12,
  4: 16,
  5: 20,
  6: 24,
  8: 32,
  10: 40,
  12: 48,
  16: 64,
  20: 80,
  24: 96,
};
```

### Component Styling Architecture

#### Styled Components with Tailwind Classes
```typescript
// Button Component Styling
const buttonStyles = {
  base: 'inline-flex items-center justify-center rounded-md font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2',
  sizes: {
    sm: 'h-9 px-3 text-sm',
    md: 'h-10 px-4 py-2',
    lg: 'h-11 px-8 text-lg',
  },
  variants: {
    primary: 'bg-primary-500 text-white hover:bg-primary-600 focus:ring-primary-500',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
    outline: 'border border-gray-300 bg-transparent hover:bg-gray-50 focus:ring-gray-500',
  },
};
```

#### Mobile-First Responsive Design
```typescript
const screenSizes = {
  sm: 640,
  md: 768,
  lg: 1024,
  xl: 1280,
  '2xl': 1536,
};

// Responsive utilities
const responsive = {
  mobile: `@media (max-width: ${screenSizes.sm - 1}px)`,
  tablet: `@media (min-width: ${screenSizes.sm}px) and (max-width: ${screenSizes.lg - 1}px)`,
  desktop: `@media (min-width: ${screenSizes.lg}px)`,
};
```

## State Management

### Redux Store Architecture

```mermaid
graph TD
    A[Redux Store] --> B[Auth Slice]
    A --> C[Products Slice]
    A --> D[Cart Slice]
    A --> E[Orders Slice]
    A --> F[POS Slice]
    A --> G[UI Slice]
    
    B --> H[User Info]
    B --> I[Auth Token]
    B --> J[Permissions]
    
    C --> K[Product List]
    C --> L[Categories]
    C --> M[Search Results]
    
    D --> N[Cart Items]
    D --> O[Total Amount]
    D --> P[Shipping Info]
    
    E --> Q[Order History]
    E --> R[Current Order]
    E --> S[Order Status]
    
    F --> T[POS Transactions]
    F --> U[Daily Summary]
    F --> V[Active Session]
    
    G --> W[Loading States]
    G --> X[Error Messages]
    G --> Y[Modal States]
```

### State Slice Definitions

#### Auth Slice
```typescript
interface AuthState {
  user: User | null;
  token: string | null;
  refreshToken: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  error: string | null;
}

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    loginStart: (state) => {
      state.isLoading = true;
      state.error = null;
    },
    loginSuccess: (state, action) => {
      state.user = action.payload.user;
      state.token = action.payload.token;
      state.refreshToken = action.payload.refreshToken;
      state.isAuthenticated = true;
      state.isLoading = false;
    },
    loginFailure: (state, action) => {
      state.error = action.payload;
      state.isLoading = false;
    },
    logout: (state) => {
      state.user = null;
      state.token = null;
      state.refreshToken = null;
      state.isAuthenticated = false;
    },
  },
});
```

#### Cart Slice with Local Storage
```typescript
interface CartState {
  items: CartItem[];
  totalItems: number;
  totalAmount: number;
  shippingInfo: ShippingInfo | null;
  paymentMethod: string | null;
}

const cartSlice = createSlice({
  name: 'cart',
  initialState: {
    items: JSON.parse(localStorage.getItem('cartItems') || '[]'),
    totalItems: 0,
    totalAmount: 0,
    shippingInfo: null,
    paymentMethod: null,
  } as CartState,
  reducers: {
    addToCart: (state, action) => {
      const { productId, variantId, quantity } = action.payload;
      const existingItem = state.items.find(item => 
        item.productId === productId && item.variantId === variantId
      );
      
      if (existingItem) {
        existingItem.quantity += quantity;
      } else {
        state.items.push({
          id: Date.now().toString(),
          productId,
          variantId,
          quantity,
          price: action.payload.price,
        });
      }
      
      // Update localStorage
      localStorage.setItem('cartItems', JSON.stringify(state.items));
      
      // Recalculate totals
      cartSlice.caseReducers.calculateTotals(state);
    },
    removeFromCart: (state, action) => {
      state.items = state.items.filter(item => item.id !== action.payload);
      localStorage.setItem('cartItems', JSON.stringify(state.items));
      cartSlice.caseReducers.calculateTotals(state);
    },
    updateQuantity: (state, action) => {
      const { id, quantity } = action.payload;
      const item = state.items.find(item => item.id === id);
      if (item) {
        item.quantity = quantity;
        localStorage.setItem('cartItems', JSON.stringify(state.items));
        cartSlice.caseReducers.calculateTotals(state);
      }
    },
    clearCart: (state) => {
      state.items = [];
      localStorage.removeItem('cartItems');
      cartSlice.caseReducers.calculateTotals(state);
    },
    calculateTotals: (state) => {
      state.totalItems = state.items.reduce((total, item) => total + item.quantity, 0);
      state.totalAmount = state.items.reduce((total, item) => total + (item.price * item.quantity), 0);
    },
  },
});
```

### State Persistence Strategy (Local Development)

| State Slice | Persistence | Storage Method |
|-------------|-------------|----------------|
| **Auth** | Persistent | localStorage (authToken, currentUser) |
| **Cart** | Persistent | localStorage (cartItems) |
| **User Preferences** | Persistent | localStorage (userPreferences) |
| **Products Cache** | Persistent | localStorage (products) |
| **UI State** | Session only | Memory only |
| **POS Data** | Persistent | localStorage (posTransactions) |
| **Orders** | Persistent | localStorage (orders) |
| **Accounting** | Persistent | localStorage (accountingEntries) |

### Development Data Management

#### Data Backup and Restore
```typescript
class DevDataManager {
  static exportData(): string {
    const allData = {
      users: LocalStorageService.get('users'),
      products: LocalStorageService.get('products'),
      categories: LocalStorageService.get('categories'),
      orders: LocalStorageService.get('orders'),
      cartItems: LocalStorageService.get('cartItems'),
      transactions: LocalStorageService.get('transactions'),
      accountingEntries: LocalStorageService.get('accountingEntries'),
    };
    return JSON.stringify(allData, null, 2);
  }

  static importData(jsonData: string): void {
    try {
      const data = JSON.parse(jsonData);
      Object.keys(data).forEach(key => {
        LocalStorageService.set(key, data[key]);
      });
      console.log('Data imported successfully');
    } catch (error) {
      console.error('Failed to import data:', error);
    }
  }

  static clearAllData(): void {
    const keys = ['users', 'products', 'categories', 'orders', 'cartItems', 'transactions', 'accountingEntries'];
    keys.forEach(key => localStorage.removeItem(key));
    DataInitializer.initializeData();
  }

  static seedDemoData(): void {
    this.clearAllData();
    // Add more comprehensive demo data
    // This will be useful for testing and demonstration
  }
}
```

## Testing Strategy

### Testing Pyramid Structure

```mermaid
graph TD
    A[E2E Tests - 10%] --> B[Integration Tests - 20%]
    B --> C[Unit Tests - 70%]
    
    A --> D[Detox/Maestro]
    A --> E[Cypress for Web]
    
    B --> F[API Testing]
    B --> G[Component Integration]
    
    C --> H[Business Logic]
    C --> I[Pure Functions]
    C --> J[Hooks Testing]
```

### Unit Testing Strategy

#### Component Testing
```typescript
// ProductCard component test
describe('ProductCard', () => {
  const mockProduct = {
    id: '1',
    name: 'Test Product',
    price: 99.99,
    discountPrice: 79.99,
    images: ['image1.jpg'],
    rating: 4.5,
    reviewCount: 123,
  };

  it('renders product information correctly', () => {
    render(<ProductCard product={mockProduct} />);
    
    expect(screen.getByText('Test Product')).toBeInTheDocument();
    expect(screen.getByText('$79.99')).toBeInTheDocument();
    expect(screen.getByText('$99.99')).toHaveStyle({ textDecoration: 'line-through' });
  });

  it('handles add to cart action', async () => {
    const mockAddToCart = jest.fn();
    render(<ProductCard product={mockProduct} onAddToCart={mockAddToCart} />);
    
    const addButton = screen.getByText('Add to Cart');
    fireEvent.press(addButton);
    
    expect(mockAddToCart).toHaveBeenCalledWith(mockProduct.id);
  });
});
```

#### Redux Testing
```typescript
// Auth slice tests
describe('authSlice', () => {
  it('should handle login success', () => {
    const initialState = { user: null, isAuthenticated: false };
    const action = loginSuccess({ user: mockUser, token: 'token123' });
    
    const newState = authSlice.reducer(initialState, action);
    
    expect(newState.user).toEqual(mockUser);
    expect(newState.isAuthenticated).toBe(true);
  });
});
```

### Integration Testing

#### API Integration Tests
```typescript
describe('Product API Integration', () => {
  beforeEach(() => {
    setupMockServer();
  });

  it('should fetch products with pagination', async () => {
    const { result } = renderHook(() => useGetProductsQuery({ page: 1, limit: 10 }));
    
    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });
    
    expect(result.current.data).toHaveLength(10);
    expect(result.current.data[0]).toHaveProperty('id');
  });
});
```

### E2E Testing Strategy

#### Critical User Flows
1. **User Registration and Login**
2. **Product Search and Filter**
3. **Add to Cart and Checkout**
4. **Order Placement and Payment**
5. **POS Transaction Processing**
6. **Admin Product Management**

#### E2E Test Example
```typescript
// Detox E2E test
describe('Checkout Flow', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  it('should complete purchase flow', async () => {
    // Login
    await element(by.id('loginButton')).tap();
    await element(by.id('emailInput')).typeText('test@example.com');
    await element(by.id('passwordInput')).typeText('password123');
    await element(by.id('submitLogin')).tap();

    // Browse and add product
    await element(by.id('homeTab')).tap();
    await element(by.id('product-1')).tap();
    await element(by.id('addToCartButton')).tap();

    // Checkout
    await element(by.id('cartTab')).tap();
    await element(by.id('checkoutButton')).tap();
    await element(by.id('paymentMethod')).tap();
    await element(by.id('confirmOrderButton')).tap();

    // Verify success
    await expect(element(by.text('Order Confirmed'))).toBeVisible();
  });
});
```

### Testing Configuration

#### Jest Configuration
```javascript
module.exports = {
  preset: 'react-native',
  setupFilesAfterEnv: ['<rootDir>/src/test/setup.ts'],
  testMatch: ['**/__tests__/**/*.test.(ts|tsx)'],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/test/**',
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  transformIgnorePatterns: [
    'node_modules/(?!(react-native|@react-native|react-navigation)/)',
  ],
};
```

### Testing Best Practices

| Testing Type | Tools | Coverage Target | Focus Areas |
|-------------|-------|----------------|-------------|
| **Unit Tests** | Jest, React Native Testing Library | 80%+ | Business logic, utilities, components |
| **Integration Tests** | Jest, MSW | 60%+ | API interactions, data flow |
| **E2E Tests** | Detox, Maestro | Critical paths | User workflows, payment |
| **Visual Tests** | Storybook, Chromatic | UI components | Design consistency |
| **Performance Tests** | Flipper, React DevTools | Key screens | Render performance |