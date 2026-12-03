# KIMHAB ORK — Coming Soon Website

![KIMHAB ORK — Coming Soon](https://i.ibb.co/5xvqtHmg/kho-og.png)

A responsive “coming soon” landing page for **KIMHAB ORK**, an affordable luxury womenswear brand based in Phnom Penh, Cambodia. The page introduces the brand, invites visitors to join its launch newsletter, and provides brand and location details.

## Application overview

- **Brand identity:** Displays the KIMHAB ORK logo and a “A New Era of Luxury Fashion” launch message.
- **Coming-soon hero:** Highlights the upcoming launch and directs visitors to the newsletter form with the “Get Notified” link.
- **Newsletter signup:** Collects an email address and submits it to FormBold. The form provides submitting, success, and error feedback, and includes a honeypot field for basic bot filtering.
- **Responsive presentation:** Uses landscape and portrait burgundy satin imagery for desktop and mobile layouts, respectively.
- **Footer:** Shows the brand name and Phnom Penh, Cambodia location.
- **SEO and sharing:** Includes page metadata, Open Graph and Twitter card details, canonical URL, robots directives, favicon assets, and a web manifest.
- **Analytics:** Vercel Analytics is rendered in production.

This repository currently contains a launch/marketing page; it does not implement product browsing, shopping cart, checkout, or customer accounts.

## Technology

- Next.js 16 with the App Router
- React 19 and TypeScript
- Tailwind CSS 4
- FormBold for newsletter submissions
- Vercel Analytics for production analytics
- `lucide-react` for interface icons

## Getting started

Use **pnpm** (the repository pins pnpm 12.3.4):

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## Configuration

Set the following environment variable in the development environment and in the deployment environment:

| Variable | Purpose |
| --- | --- |
| `FORMBOLD_FORM_ID` | FormBold form ID used to build the newsletter submission endpoint. Without it, newsletter signup is unavailable and the form displays that state. |

The app does not require a database for its current functionality. Newsletter addresses are submitted to FormBold rather than stored by this Next.js application.

## Project structure

```text
app/
  globals.css       Global styles and theme tokens
  layout.tsx        Root layout, metadata, font, and production analytics
  page.tsx          Composes the launch page
components/
  coming-soon-header.tsx
  coming-soon-hero.tsx
  newsletter-signup.tsx
  site-footer.tsx
  ui/button.tsx     Shared button primitive
public/             Brand imagery, logos, icons, and web manifest
```

## Available scripts

```bash
pnpm dev      # Start the local development server
pnpm build    # Create a production build
pnpm start    # Serve the production build
```

## Deployment

Deploy as a Next.js application (for example, on Vercel). Configure `FORMBOLD_FORM_ID` in the deployment environment for newsletter signup, and ensure the canonical domain and social-preview metadata in `app/layout.tsx` match the production site.
