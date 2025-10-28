# Multi-Tenant Nuxt 3 with ISR - Cloudflare Configuration Guide

This repository demonstrates a simple multi-tenant Nuxt 3 application with ISR (Incremental Static Regeneration) and provides Cloudflare configuration instructions to resolve domain context issues during ISR revalidation.

## Problem Statement

When using ISR with multi-tenant applications on Vercel, automatic revalidation requests can lose domain context, leading to 404 errors. This happens because:

1. Initial user requests work fine (headers/params present)
2. Background ISR revalidation requests bypass CDN
3. Domain context is intermittently lost during revalidation
4. Domain context is missing from the request

## Solution: Cloudflare Configuration

The key to solving this issue is proper Cloudflare configuration to ensure domain context is preserved during ISR revalidation requests.

## Current Implementation

### Simple Tenant Page (`/pages/home/[tenant].vue`)
- Dynamic route that captures tenant parameter
- ISR with 60-second revalidation
- Basic tenant-specific content display

### Nuxt Configuration (`nuxt.config.ts`)
```typescript
export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  devtools: { enabled: true },
  
  routeRules: {
    '/home/**': { isr: 60 }
  }
})
```

## Cloudflare Configuration

### High-Level Solution

Configure Cloudflare to rewrite URLs so the tenant domain is included in the request path. This ensures domain context is preserved during ISR revalidation.

### What Should Happen

**Before Cloudflare rewrite:**
- User visits: `acme.checkly-status-page.com/incidents`
- Request goes to Vercel as: `your-app.vercel.app/incidents`

**After Cloudflare rewrite:**
- User visits: `acme.checkly-status-page.com/incidents`  
- Request goes to Vercel as: `your-app.vercel.app/home/acme.checkly-status-page.com/incidents`

### Cloudflare Configuration Needed

1. **URL Rewrite Rule**: Rewrite tenant domain requests to include the domain in the path
2. **Host Header**: Set Host header to your Vercel app domain for proper routing

### Benefits

- Domain context is embedded in the URL path
- Works consistently during ISR revalidation
- No need to parse headers or query parameters
- Simple and reliable approach

## Testing the Configuration

### 1. Local Testing

```bash
# Start development server
pnpm dev

# Test different tenant routes
curl "http://localhost:3000/home/acme"
curl "http://localhost:3000/home/beta"
curl "http://localhost:3000/home/demo"
```

### 2. Production Testing

Deploy to Vercel and test with different domains:

```bash
# Test tenant routes directly
curl "https://your-app.vercel.app/home/acme.checkly-status-page.com"
curl "https://your-app.vercel.app/home/custom.example.com"
```

### 3. ISR Revalidation Testing

To test ISR revalidation:

1. Visit a tenant page (e.g., `/home/acme`)
2. Wait 60+ seconds
3. Check Vercel function logs for revalidation requests
4. Verify domain context is preserved

## Implementation in Your Application

### Extract Domain Context

With URL rewriting, your tenant page can simply extract the domain from the URL:

```javascript
// In your Nuxt page
const route = useRoute()
const tenant = route.params.tenant // This will be the full domain

// Example URLs after Cloudflare rewrite:
// /home/acme.checkly-status-page.com/incidents
// /home/custom.example.com/incidents
```

