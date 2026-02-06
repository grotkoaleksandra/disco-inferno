# CLAUDE.md - Premium Chocolate E-Commerce

This file provides context for Claude (AI assistant) when working on this codebase.

> **IMPORTANT: You have direct database access!**
> Always run SQL migrations directly using `psql` - never ask the user to run SQL manually.

> **IMPORTANT: Push changes immediately!**
> This is a GitHub Pages site - changes only go live after pushing.
> Always `git push` as soon as changes are ready.

> **IMPORTANT: First-time setup!**
> If the Supabase CLI is not installed or linked, run:
> `npx supabase login && npx supabase link --project-ref YOUR_REF`

## Project Overview

Premium Chocolate E-Commerce is an online store for artisanal/premium chocolate products. It manages products, categories, orders, customers, and reviews.

**Tech Stack:**
- Frontend: Vanilla HTML/CSS/JavaScript (no framework)
- Backend: Supabase (PostgreSQL + Storage + Auth)
- Hosting: GitHub Pages (static site)
- Email: Resend (order confirmations, notifications)
- AI: Google Gemini (product recommendations, chatbot)

**Live URLs:**
- Public store: https://grotkoaleksandra.github.io/disco-inferno/
- Admin dashboard: https://grotkoaleksandra.github.io/disco-inferno/admin/

## Folder Structure

```
/                   → Landing page / storefront
/admin/             → Admin dashboard
/products/          → Product listing & detail pages
/cart/              → Shopping cart
/checkout/          → Checkout flow
/shared/            → Shared JS modules (supabase client, services)
/supabase/functions → Edge functions (email, AI)
/public/images/     → Static assets
```

## Deployment

Push to main and it's live. No build step, no PR process.
**For Claude:** Always push changes immediately.

## Conventions

1. Use toast notifications, not alert()
2. Filter archived items client-side
3. Don't expose personal info in public views
4. Client-side image compression for files > 500KB
