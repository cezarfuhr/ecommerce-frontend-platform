# E-commerce Frontend Platform

> 🚧 **Project Under Development** | Modern, responsive e-commerce storefront with React and Next.js

## Overview

Production-ready e-commerce frontend platform built with Next.js 14, featuring server-side rendering, optimized performance, and seamless integration with headless commerce backends. Designed to complement microservices architectures with a focus on user experience, conversion optimization, and scalability.

## Features

### 🛒 Shopping Experience

- **Product Catalog** - Grid and list views with filtering and sorting
- **Advanced Search** - Full-text search with autocomplete and suggestions
- **Product Details** - High-quality images, zoom, 360° view, video
- **Smart Filtering** - Faceted search by category, price, brand, attributes
- **Quick View** - Modal product preview without page navigation
- **Product Comparison** - Compare multiple products side-by-side
- **Wishlist** - Save favorite products for later
- **Recently Viewed** - Track browsing history

### 🛍️ Shopping Cart & Checkout

- **Persistent Cart** - Cart synced across devices and sessions
- **Cart Summary** - Real-time price calculations with discounts
- **Guest Checkout** - Optional checkout without account creation
- **Multi-step Checkout** - Clear, progressive checkout flow
- **Address Autocomplete** - Google Maps API integration
- **Multiple Payment Methods** - Credit card, PayPal, Apple Pay, Google Pay
- **Order Summary** - Clear breakdown of items, shipping, taxes
- **Promo Codes** - Discount and coupon code support

### 👤 User Account

- **Account Dashboard** - Order history, saved addresses, preferences
- **Order Tracking** - Real-time shipment tracking
- **Save for Later** - Move cart items to wishlist
- **Reorder** - Quick reorder from past purchases
- **Reviews & Ratings** - Product review submission and display
- **Address Book** - Multiple shipping and billing addresses
- **Payment Methods** - Saved payment methods management

### 📱 Responsive Design

- **Mobile-First** - Optimized for mobile devices
- **Progressive Web App** - Installable, works offline
- **Touch Optimized** - Swipe gestures, touch-friendly UI
- **Adaptive Images** - Responsive images with lazy loading
- **Dark Mode** - System-aware theme switching

### ⚡ Performance

- **Next.js 14** - App Router with React Server Components
- **Static Generation** - Pre-rendered product pages for speed
- **Incremental Static Regeneration** - Update static pages on-demand
- **Image Optimization** - Next.js Image component with WebP
- **Code Splitting** - Automatic route-based code splitting
- **Edge Caching** - CDN-optimized delivery

### 🎨 Customization

- **Theming System** - Custom colors, fonts, spacing
- **Component Library** - Reusable UI components
- **Layout Variations** - Multiple homepage and product page layouts
- **Mega Menu** - Customizable navigation menus
- **Banner System** - Promotional banners and hero sections
- **CMS Integration** - Headless CMS for content pages

### 🔌 Backend Integration

- **REST API Client** - Axios-based API integration
- **GraphQL Support** - Apollo Client for GraphQL APIs
- **Microservices Ready** - Designed for distributed backends
- **WebSocket Support** - Real-time updates (stock, pricing)
- **State Management** - Zustand for client-side state
- **Data Caching** - TanStack Query for server state

### 📊 Analytics & Marketing

- **Google Analytics 4** - Enhanced e-commerce tracking
- **Facebook Pixel** - Conversion tracking and retargeting
- **Google Tag Manager** - Tag management system
- **SEO Optimized** - Meta tags, structured data, sitemaps
- **A/B Testing** - Experiment framework integration
- **Heatmaps** - User behavior tracking (Hotjar, Clarity)

### 🔐 Security

- **HTTPS Only** - Secure connection enforced
- **CSP Headers** - Content Security Policy
- **XSS Protection** - Input sanitization
- **CSRF Tokens** - Cross-site request forgery protection
- **Rate Limiting** - API request throttling
- **PCI Compliance** - Payment card industry standards

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Users / Browsers                        │
└─────────────────┬───────────────────────────────────────────┘
                  │ HTTPS
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                   CDN (Cloudflare/Vercel)                    │
│              Static Assets & Edge Caching                    │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Next.js Frontend (App Router)                   │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Server Components  │  Client Components           │    │
│  │  - Product Pages    │  - Shopping Cart             │    │
│  │  - Category Pages   │  - User Interactions         │    │
│  │  - SEO/Metadata     │  - Form Validation           │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┼─────────┐
        │         │         │
        ▼         ▼         ▼
┌───────────┐ ┌──────────┐ ┌──────────┐
│ Products  │ │  Cart &  │ │  User    │
│    API    │ │ Checkout │ │   Auth   │
│           │ │   API    │ │   API    │
└───────────┘ └──────────┘ └──────────┘
        │         │         │
        └─────────┼─────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Microservices Backend                           │
│  (See: github.com/cezarfuhr/microservices-e-commerce)       │
└─────────────────────────────────────────────────────────────┘
```

## Repository Structure

```
ecommerce-frontend-platform/
├── src/
│   ├── app/
│   │   ├── (shop)/
│   │   │   ├── page.tsx                 # Homepage
│   │   │   ├── products/
│   │   │   │   ├── [slug]/
│   │   │   │   │   └── page.tsx         # Product detail
│   │   │   │   └── page.tsx             # Product listing
│   │   │   ├── categories/
│   │   │   │   └── [category]/
│   │   │   │       └── page.tsx
│   │   │   ├── cart/
│   │   │   │   └── page.tsx
│   │   │   └── checkout/
│   │   │       └── page.tsx
│   │   ├── account/
│   │   │   ├── orders/
│   │   │   ├── wishlist/
│   │   │   └── settings/
│   │   ├── api/
│   │   │   └── revalidate/
│   │   │       └── route.ts
│   │   ├── layout.tsx
│   │   └── not-found.tsx
│   ├── components/
│   │   ├── product/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   ├── ProductDetail.tsx
│   │   │   ├── ProductGallery.tsx
│   │   │   └── ProductFilters.tsx
│   │   ├── cart/
│   │   │   ├── CartDrawer.tsx
│   │   │   ├── CartItem.tsx
│   │   │   └── CartSummary.tsx
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx
│   │   │   ├── ShippingForm.tsx
│   │   │   └── PaymentForm.tsx
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Navigation.tsx
│   │   │   └── MobileMenu.tsx
│   │   └── ui/
│   │       ├── Button.tsx
│   │       ├── Input.tsx
│   │       ├── Modal.tsx
│   │       └── Toast.tsx
│   ├── lib/
│   │   ├── api/
│   │   │   ├── products.ts
│   │   │   ├── cart.ts
│   │   │   ├── checkout.ts
│   │   │   └── auth.ts
│   │   ├── utils/
│   │   │   ├── formatters.ts
│   │   │   ├── validators.ts
│   │   │   └── helpers.ts
│   │   └── config.ts
│   ├── store/
│   │   ├── cartStore.ts
│   │   ├── userStore.ts
│   │   └── uiStore.ts
│   ├── hooks/
│   │   ├── useCart.ts
│   │   ├── useProduct.ts
│   │   └── useCheckout.ts
│   ├── types/
│   │   ├── product.ts
│   │   ├── cart.ts
│   │   └── user.ts
│   └── styles/
│       └── globals.css
├── public/
│   ├── images/
│   └── icons/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.example
├── next.config.js
├── tailwind.config.js
└── package.json
```

## Quick Start

### Prerequisites

- Node.js 18+
- Backend API (microservices-e-commerce-backend or compatible)

### Installation

```bash
# Clone repository
git clone https://github.com/cezarfuhr/ecommerce-frontend-platform.git
cd ecommerce-frontend-platform

# Install dependencies
npm install

# Configure environment
cp .env.example .env.local
# Edit .env.local with your API endpoints

# Run development server
npm run dev

# Open http://localhost:3000
```

### Environment Variables

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_WS_URL=ws://localhost:5000

# Payment Gateways
NEXT_PUBLIC_STRIPE_KEY=pk_test_...
PAYPAL_CLIENT_ID=...

# Analytics
NEXT_PUBLIC_GA_ID=G-...
NEXT_PUBLIC_FB_PIXEL_ID=...

# Maps
NEXT_PUBLIC_GOOGLE_MAPS_KEY=...

# CMS (Optional)
CONTENTFUL_SPACE_ID=...
CONTENTFUL_ACCESS_TOKEN=...
```

### Build & Deploy

```bash
# Production build
npm run build

# Start production server
npm start

# Deploy to Vercel
vercel deploy --prod

# Deploy to custom server
docker build -t ecommerce-frontend .
docker run -p 3000:3000 ecommerce-frontend
```

## API Integration Examples

### Fetch Products

```typescript
// lib/api/products.ts
import { Product } from '@/types/product';

export async function getProducts(params?: {
  category?: string;
  search?: string;
  page?: number;
  limit?: number;
}): Promise<{ products: Product[]; total: number }> {
  const searchParams = new URLSearchParams(params as any);
  const response = await fetch(
    `${process.env.NEXT_PUBLIC_API_URL}/products?${searchParams}`
  );
  return response.json();
}

export async function getProduct(slug: string): Promise<Product> {
  const response = await fetch(
    `${process.env.NEXT_PUBLIC_API_URL}/products/${slug}`
  );
  return response.json();
}
```

### Shopping Cart

```typescript
// store/cartStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartItem {
  productId: string;
  quantity: number;
  variant?: string;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (productId: string) => void;
  updateQuantity: (productId: string, quantity: number) => void;
  clearCart: () => void;
}

export const useCart = create<CartStore>()(
  persist(
    (set) => ({
      items: [],
      addItem: (item) =>
        set((state) => ({
          items: [...state.items, item],
        })),
      removeItem: (productId) =>
        set((state) => ({
          items: state.items.filter((i) => i.productId !== productId),
        })),
      updateQuantity: (productId, quantity) =>
        set((state) => ({
          items: state.items.map((i) =>
            i.productId === productId ? { ...i, quantity } : i
          ),
        })),
      clearCart: () => set({ items: [] }),
    }),
    { name: 'cart-storage' }
  )
);
```

### Checkout Process

```typescript
// app/checkout/page.tsx
'use client';

import { useState } from 'react';
import { useCart } from '@/store/cartStore';
import { createOrder } from '@/lib/api/checkout';

export default function CheckoutPage() {
  const { items, clearCart } = useCart();
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (formData: CheckoutFormData) => {
    setLoading(true);
    try {
      const order = await createOrder({
        items,
        shipping: formData.shipping,
        payment: formData.payment,
      });

      clearCart();
      router.push(`/order-confirmation/${order.id}`);
    } catch (error) {
      console.error('Checkout failed:', error);
    } finally {
      setLoading(false);
    }
  };

  return <CheckoutForm onSubmit={handleSubmit} loading={loading} />;
}
```

## Component Examples

### Product Card

```typescript
// components/product/ProductCard.tsx
import Image from 'next/image';
import Link from 'next/link';
import { Product } from '@/types/product';

export function ProductCard({ product }: { product: Product }) {
  return (
    <div className="group relative">
      <Link href={`/products/${product.slug}`}>
        <div className="aspect-square overflow-hidden rounded-lg bg-gray-100">
          <Image
            src={product.images[0]}
            alt={product.name}
            width={400}
            height={400}
            className="object-cover transition group-hover:scale-105"
          />
        </div>
        <div className="mt-4">
          <h3 className="text-sm font-medium">{product.name}</h3>
          <p className="mt-1 text-lg font-semibold">
            ${product.price.toFixed(2)}
          </p>
        </div>
      </Link>
      <button
        onClick={() => addToCart(product)}
        className="mt-2 w-full rounded-md bg-black py-2 text-white hover:bg-gray-800"
      >
        Add to Cart
      </button>
    </div>
  );
}
```

## Technology Stack

### Frontend Framework

- **Next.js 14** - React framework with App Router
- **React 18** - UI library with Server Components
- **TypeScript** - Type-safe development

### Styling

- **Tailwind CSS** - Utility-first CSS framework
- **HeadlessUI** - Unstyled accessible components
- **Radix UI** - Primitive UI components
- **Framer Motion** - Animation library

### State Management

- **Zustand** - Lightweight state management
- **TanStack Query** - Server state management
- **React Hook Form** - Form state management

### API & Data

- **Axios** - HTTP client
- **SWR** - Data fetching hooks
- **GraphQL (optional)** - Apollo Client

### Payments

- **Stripe** - Credit card processing
- **PayPal SDK** - PayPal integration
- **Apple Pay / Google Pay** - Wallet payments

### Analytics & SEO

- **next-seo** - SEO optimization
- **Google Analytics** - Web analytics
- **Schema.org** - Structured data

### Testing

- **Jest** - Unit testing
- **React Testing Library** - Component testing
- **Playwright** - E2E testing
- **Cypress** - Integration testing

### Dev Tools

- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Husky** - Git hooks
- **Commitlint** - Commit message linting

## Best Practices

### Performance

- Use Next.js Image component for optimized images
- Implement lazy loading for below-the-fold content
- Enable ISR for product pages
- Use dynamic imports for heavy components
- Minimize JavaScript bundle size

### SEO

- Generate dynamic sitemaps
- Implement structured data (Product, BreadcrumbList)
- Optimize meta tags and Open Graph
- Use semantic HTML
- Ensure fast Core Web Vitals

### Accessibility

- ARIA labels for interactive elements
- Keyboard navigation support
- Screen reader compatibility
- Color contrast compliance (WCAG AA)
- Focus indicators

### Security

- Sanitize user inputs
- Implement CSRF protection
- Use HTTPS only
- Validate on client and server
- Regular dependency updates

## Development Roadmap

### Phase 1: Core Features (Q2 2024)

- [x] Project setup with Next.js 14
- [ ] Product catalog and detail pages
- [ ] Shopping cart functionality
- [ ] Basic checkout flow
- [ ] User authentication

### Phase 2: Enhanced UX (Q3 2024)

- [ ] Advanced filtering and search
- [ ] Wishlist and favorites
- [ ] Product reviews and ratings
- [ ] Order tracking
- [ ] Mobile app (React Native)

### Phase 3: Optimization (Q4 2024)

- [ ] Performance optimization
- [ ] A/B testing framework
- [ ] Personalization engine
- [ ] Advanced analytics
- [ ] PWA features

### Phase 4: Advanced Features (2025)

- [ ] AR product preview
- [ ] Live shopping events
- [ ] AI-powered recommendations
- [ ] Multi-currency support
- [ ] Multi-language support

## Contributing

Contributions welcome! Please see CONTRIBUTING.md for guidelines.

## License

MIT License - See LICENSE file for details

## Contact

**Cezar Fuhr**
- Portfolio: [primoia.dev](https://www.primoia.dev)
- GitHub: [@cezarfuhr](https://github.com/cezarfuhr)
- Email: primoia.dev@gmail.com

---

⭐ Star this repo if you find it useful for building e-commerce experiences!
