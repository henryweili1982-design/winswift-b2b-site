# WINSWIFT B2B Website

A first-version English B2B official website for WINSWIFT, built with Next.js App Router.

## Positioning

**WINSWIFT — Smart Product Solutions for Global Retailers & E-commerce Brands**

The site is designed as a B2B inquiry website and AI-readable product knowledge base for:

- Portable cleaning appliances
- Car vacuum cleaners and car care products
- Tire inflators and jump starter inflators
- Outdoor electronics and seasonal lifestyle products
- OEM/ODM private label cooperation

## Pages

- `/` Home
- `/products` Product portfolio
- `/brands` WinHome / Wintiik / WinMaster / WinLife
- `/oem-odm` OEM/ODM service
- `/resources` Procurement knowledge base
- `/about` Company introduction
- `/contact` Inquiry page

## GEO / AI Search Features Included

- Clean HTML text content, not image-only pages
- Clear product categories and buyer-oriented page titles
- Organization and product structured data via JSON-LD
- `robots.txt` allowing OAI-SearchBot, PerplexityBot, Googlebot and Bingbot
- `sitemap.xml`
- `llms.txt` for AI-readable company/product summary
- FAQ-style content and comparison/resource topics

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Deploy to Vercel

1. Upload this folder to GitHub.
2. Import the GitHub repository in Vercel.
3. Framework preset: Next.js.
4. Build command: `npm run build`.
5. Output directory: leave default.

## Important To Replace Before Final Launch

- Replace `https://www.winswift.com` in `app/lib/data.ts`, `public/robots.txt`, and `public/sitemap.xml` if your final domain is different.
- Replace `sales@winswift.com` with the correct inquiry email.
- Connect the contact form to your preferred form backend or CRM.
- Add real product images and downloadable catalog when ready.
