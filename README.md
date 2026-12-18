# Bisku Market — Website Showcase

Screenshots of the **Bisku Market** website: an online neighborhood grocery store with delivery within 3.5 km, available in English and Arabic (right-to-left).

> [!NOTE]
> **This repository is a visual showcase only.**
> The source code is proprietary and owned by the client, so it is not publicly available. The screenshots below show the product as it runs; they contain no code or private data.

## Highlights

- Bilingual storefront in English and Arabic, with a full right-to-left layout
- Responsive design for desktop and mobile
- Home page with a banner carousel, shopping aisles, categories, promo banners and product carousels
- Category browsing, product search, product details and offers
- Cart, checkout, order tracking, saved addresses with a map picker, favorites and push notifications for signed-in users
- SEO: localized metadata, `hreflang` links, sitemap and Open Graph images

## Tech stack

- **Framework:** Next.js (App Router, Server Components, Cache Components), React, TypeScript
- **Styling:** Tailwind CSS
- **Internationalization:** next-intl (English and Arabic, RTL)
- **State and data:** TanStack Query, Zustand, Zod validation
- **Maps:** Leaflet with OpenStreetMap
- **Architecture:** Clean Architecture with feature slices (domain, data, presentation)
- **Testing:** Vitest for unit tests, Playwright for end-to-end tests, CI on GitHub Actions

## Screenshots

Each image shows the page on desktop (left) and mobile (right).

### Home

<img src="screenshots/home.jpg" alt="Home page on desktop and mobile" width="100%">

<details>
<summary><b>Full home page</b> (top to bottom)</summary>
<br>

**Desktop**

<img src="screenshots/home-desktop-full.jpg" alt="Full home page on desktop" width="800">

**Mobile**

<img src="screenshots/home-mobile-full.jpg" alt="Full home page on mobile" width="320">

</details>

### Arabic (right-to-left)

<img src="screenshots/home-ar.jpg" alt="Arabic home page on desktop and mobile" width="100%">

<img src="screenshots/product-ar.jpg" alt="Arabic product page on desktop and mobile" width="100%">

### Categories

<img src="screenshots/categories.jpg" alt="All categories on desktop and mobile" width="100%">

<img src="screenshots/category.jpg" alt="Category page on desktop and mobile" width="100%">

### Product details

<img src="screenshots/product.jpg" alt="Product page on desktop and mobile" width="100%">

### Offers

<img src="screenshots/offers.jpg" alt="Offers page on desktop and mobile" width="100%">

### Search

<img src="screenshots/search.jpg" alt="Search results on desktop and mobile" width="100%">

### Log in

<img src="screenshots/login.jpg" alt="Log in page on desktop and mobile" width="100%">

## Rights

All screenshots, the Bisku Market name, logo and product data belong to their respective owners. They are shown here for portfolio purposes only and may not be reused.
