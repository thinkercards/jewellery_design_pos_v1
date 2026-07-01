# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Jewellery Design POS** is a modern, premium mobile shopping app for imitation jewellery and cosmetics (Katariya brand). The app is designed to be image-focused, elegant, and fast—functioning as a digital jewellery showroom.

**Status**: Design phase complete. Architecture and UI/UX specifications finalized. Ready for development.

## Key Design & Business Rules

### Core Design Philosophy
- **Premium, image-focused** digital showroom with minimal text
- **White/cream background** with **black and gold accents**
- **One-handed mobile navigation** with large, clean product cards
- Rounded buttons, soft shadows, clear spacing (card radius: 14–18px, button radius: 10–14px)
- Main font: Poppins, Inter, or similar modern clean typeface
- Product images must be the primary attraction—never text-heavy

### Critical Business Rules

**Price Rule**: Display products **only at Retail Price**. Never expose wholesale, trade, distributor, or purchase prices.

**Stock Rule**: 
- Only active products with online available stock appear
- Online available stock = Physical Stock − Reserved Online Stock
- Revalidate stock before checkout
- POS remains the master stock system

**Image Performance** (10,000+ products):
- Never store image files in database; use cloud image URLs
- Lazy loading and image caching mandatory
- Thumbnail in list view, high-res only in product detail
- Compress images before upload; use CDN/optimization where possible

## Architecture

### Core Screens & Features

**Main Navigation** (Bottom Tab Bar):
- Home | Categories | Wishlist | Cart | My Account

**Key Screens** (from design spec):
1. **Splash & Onboarding** – Katariya logo, premium black background with gold
2. **Home** – Hero banners, categories, trending/bestsellers, budget filters, recommendations
3. **Product Listing** – Two-column grid, filters (price, category, occasion, material, colour, stock), sort, pagination/lazy loading
4. **Product Detail** – Large image gallery with zoom, price/discount, variants, description, material/care, delivery estimate, matching suggestions, frequently bought together
5. **Wishlist & Cart** – Save designs, manage quantities, apply coupons
6. **Checkout** – Address, payment methods (UPI, Google Pay, PhonePe, cards, net banking, wallet, COD)
7. **Order Management** – Confirmation, tracking timeline, order history with tabs (All, Pending, Processing, Shipped, Delivered, Cancelled)
8. **User Account** – Profile, orders, wishlist, addresses, support, settings

### Backend Integration

The app must sync with **RetailBoom Online Server** for:
- Product and category data
- Retail pricing
- Online stock levels
- Product images (via cloud URLs)
- Cart, checkout, and order creation
- Order tracking
- Wishlist management
- Customer profile and addresses
- Push notifications

### Payment Integration
- **Razorpay** for card, UPI, net banking, and wallet payments
- **Cash on Delivery (COD)** option available
- Track payment status: Paid, Processing, Failed, COD, Refund Pending, Refunded

## Development Setup

### No Source Code Yet

This repository currently contains **design specifications only**. Implementation will begin with:
1. **Frontend**: Mobile app (Android-first, iOS-compatible) – likely React Native or Flutter
2. **API Layer**: Integration with RetailBoom server
3. **State Management**: Shopping cart, wishlist, user auth, order state
4. **Asset Storage**: Cloud-based image URLs (no local DB storage)

### Design Reference Files

- `Assets/Documents/DESIGN_POS.md` – Customer experience plan
- `Assets/Documents/Katariya Cosmetics App Design Specification.md` – Complete UI/UX spec (screens, layouts, components, business rules)
- `Assets/MockupVersion1/` – HTML/mockup prototypes for reference

### Component Architecture (From Design Spec)

The design requires reusable, responsive components:
- **Product Card** – Image, name, price, MRP, discount %, tags (New/Best Seller/Limited Stock), wishlist icon, quick add
- **Banner Card** – Hero promotions with carousel
- **Category Card** – Category image/icon with explore arrow
- **Offer Tag** – Visual tag for promotions
- **Status Badge** – New, Best Seller, Limited Stock, Out of Stock, etc.
- **Quantity Selector** – +/− control with validation
- **Price Summary** – MRP, discount, delivery charge, total
- **Order Tracking Timeline** – Visual timeline of order status
- **Empty State & Loading** – Shimmer effects, "no results" screens, error retry states
- **Variant Selection Sheet** – Bottom sheet for colour/size/design options

## Key Decisions & Constraints

1. **Mobile-First**: Designed for Android screen sizes; iOS support required without redesign
2. **Lazy Loading**: Pagination or infinite scroll mandatory (do not load all products at once)
3. **Stock Validation**: Always revalidate stock and pricing at checkout (not just in cart)
4. **Pincode-Based Delivery**: Validate delivery availability per pincode; show delivery estimate in product detail
5. **Matching Recommendations**: E.g., necklace set → matching earrings → bangles → rings (cross-selling to increase AOV)
6. **Push Notifications**: For new arrivals, wishlist price drops, festival offers, birthdays, abandoned cart
7. **WhatsApp Integration**: Customer support button with WhatsApp link
8. **Guest Browsing Allowed**: Login required only for checkout

## Current Status & Next Steps

- ✅ Design specifications complete
- ✅ UI/UX mockups created
- ⏳ Awaiting development implementation
- 📋 Future features: Video on product detail, invoice download, return/exchange flow, loyalty points, referral rewards

## Design Documentation Location

All visual references, screen layouts, and detailed specifications are in:
- `Assets/Documents/DESIGN_POS.md`
- `Assets/Documents/Katariya Cosmetics App Design Specification.md`

Refer to these files for exact spacing, colours, button states, and screen transitions before implementing any screen or component.
