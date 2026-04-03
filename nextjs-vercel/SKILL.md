---
name: nextjs-vercel
description: "Use when building, modifying, or deploying Next.js applications with React, Tailwind CSS, and Vercel. Triggers on Next.js components, pages, layouts, API routes, Vercel deployment, and frontend development tasks."
---

# Next.js + Vercel Expert

## Overview

Production-grade Next.js development with React 19, Tailwind CSS 4, and Vercel deployment. Follows App Router patterns and modern conventions.

## Tech Stack Defaults

- **Framework**: Next.js 15+ (App Router)
- **React**: 19 with Server Components by default
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript
- **Deployment**: Vercel
- **Animation**: Framer Motion (when needed)

## App Router Conventions

### File Structure
```
src/app/
├── layout.tsx          # Root layout (Server Component)
├── page.tsx            # Home page
├── loading.tsx         # Loading UI
├── error.tsx           # Error boundary ('use client')
├── not-found.tsx       # 404 page
├── globals.css         # Global styles
├── (group)/            # Route groups (no URL impact)
│   └── page.tsx
├── api/
│   └── route.ts        # API Route Handler
└── [slug]/
    └── page.tsx        # Dynamic route
```

### Server vs Client Components

**Server Components (default):**
- Fetch data directly (async/await)
- Access backend resources
- Keep sensitive info server-side
- NO useState, useEffect, onClick, browser APIs

**Client Components ('use client'):**
- Interactive UI (forms, buttons, modals)
- useState, useEffect, useRef
- Browser APIs (localStorage, window)
- Event handlers (onClick, onChange)

**Rule:** Start with Server Components. Add 'use client' only when you need interactivity.

### Data Fetching Patterns

```typescript
// Server Component - direct fetch
async function ProductPage({ params }: { params: { id: string } }) {
  const product = await db.product.findUnique({ where: { id: params.id } });
  return <ProductDetail product={product} />;
}

// Server Action - form mutations
'use server'
async function createOrder(formData: FormData) {
  const order = await db.order.create({ data: { ... } });
  revalidatePath('/orders');
  redirect(`/orders/${order.id}`);
}
```

### API Routes (Route Handlers)

```typescript
// app/api/webhooks/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const body = await request.json();
  // Process webhook
  return NextResponse.json({ success: true });
}
```

## Tailwind CSS 4 Patterns

### Key Changes from v3
- CSS-first configuration (no tailwind.config.js needed)
- Import with `@import "tailwindcss"` in CSS
- New `@theme` directive for custom values
- Native CSS variables for theming

```css
/* globals.css */
@import "tailwindcss";

@theme {
  --color-primary: #6366f1;
  --color-secondary: #8b5cf6;
  --font-heading: "Poppins", sans-serif;
}
```

### Responsive Design (Mobile First)
```tsx
<div className="px-4 md:px-8 lg:px-16">
  <h1 className="text-2xl md:text-4xl lg:text-6xl">
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
```

### Dark Mode
```tsx
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
```

## Component Patterns

### Reusable Button
```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
}

export function Button({ variant = 'primary', size = 'md', loading, children, ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded-lg font-medium transition-colors disabled:opacity-50',
        variants[variant],
        sizes[size]
      )}
      disabled={loading || props.disabled}
      {...props}
    >
      {loading ? <Spinner /> : children}
    </button>
  );
}
```

### Loading States
```tsx
// app/loading.tsx - automatic loading UI
export default function Loading() {
  return <div className="animate-pulse">Loading...</div>;
}
```

## Vercel Deployment

### Pre-Deploy Checklist
1. `npm run build` passes without errors
2. No TypeScript errors
3. Environment variables set in Vercel dashboard
4. `vercel.json` configured if needed

### Common vercel.json
```json
{
  "framework": "nextjs",
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "Access-Control-Allow-Origin", "value": "*" }
      ]
    }
  ]
}
```

### Environment Variables
- Use `NEXT_PUBLIC_` prefix for client-side variables
- Never expose API keys without `NEXT_PUBLIC_` prefix
- Set in Vercel dashboard: Settings > Environment Variables

### Deploy Commands
```bash
# Preview deployment
npx vercel

# Production deployment
npx vercel --prod

# Check deployment status
npx vercel ls
```

## Performance Best Practices

1. **Images**: Use `next/image` with width/height or fill
2. **Fonts**: Use `next/font` for zero layout shift
3. **Dynamic imports**: `next/dynamic` for heavy components
4. **Metadata**: Use `generateMetadata` for SEO
5. **Caching**: Use `revalidate` for ISR

```tsx
// Optimized image
import Image from 'next/image';
<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority />

// Optimized font
import { Poppins } from 'next/font/google';
const poppins = Poppins({ subsets: ['latin'], weight: ['400', '600', '700'] });

// Dynamic import
const HeavyChart = dynamic(() => import('./Chart'), { loading: () => <Skeleton /> });
```

## Frontend Design Quality

Avoid "AI slop" aesthetics:
- Use distinctive fonts (not just Inter/Roboto)
- Bold color palettes with personality
- Asymmetric layouts when appropriate
- Subtle micro-interactions and transitions
- Real content, not lorem ipsum
- Whitespace as a design element

## Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Using `useEffect` for data fetching | Use Server Components or Server Actions |
| Giant client components | Split into server + small client parts |
| Missing `key` prop in lists | Always use unique, stable keys |
| Hardcoding URLs | Use env variables: `process.env.NEXT_PUBLIC_API_URL` |
| Not handling loading/error states | Add loading.tsx and error.tsx |
| Using `<a>` for internal links | Use `next/link` |
