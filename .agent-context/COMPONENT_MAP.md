# Component Map

## Application shell and page selection

| Module | Responsibility | Reuse/relationships |
|---|---|---|
| `index.tsx` | Finds `#root`, creates the React root, wraps with StrictMode and HelmetProvider, renders global SEO and App. Throws if root element is missing. | Browser entry. |
| `App.tsx` | Owns home/booking/service view state, scroll progress and smooth-scroll setup; composes home sections and lazy-loads three sections. | Passes callbacks to Navbar, Hero, Services, Contact, and service page layout. |
| `components/SEO.tsx` | Adds global title, canonical, Open Graph, Twitter, geographic, and indexing metadata through Helmet. | Rendered once at the application root; values are static unless props are supplied. |

## Home page sections and navigation

| Module | Responsibility | Reuse/relationships |
|---|---|---|
| `components/Navbar.tsx` | Desktop/mobile section navigation, scroll-sensitive styling, mobile menu, booking CTA. | Receives `onOpenBooking` from App; anchor links target home sections. |
| `components/Hero.tsx` | Landing hero, parallax image, scroll indicator, portfolio anchor, booking CTA. | Receives `onOpenBooking`. |
| `components/Services.tsx` | Three service cards and service selection callback. Contains an internal `ServiceCard`. | Receives `onExploreService`; uses `ServiceType` from service data. |
| `components/Craftsmanship.tsx` | Static artisan/craftsmanship and signature collection content. | Lazy-loaded in App. |
| `components/WoodSculptures.tsx` | Static joinery/decor section and internal mouse-driven `TiltCard`. | Lazy-loaded in App; image source is external. |
| `components/Portfolio.tsx` | Visible exported component is a "Coming Soon" portfolio section. File also contains unused project data and an unrendered `PortfolioItem` gallery implementation. | Lazy-loaded in App; does not receive data or API props. |
| `components/Contact.tsx` | Static email/address, Instagram link, privacy/terms alert handlers, booking CTA. | Receives `onOpenBooking`; does not publish phone numbers or phone-linked messaging links. |

## Booking and service views

| Module | Responsibility | Reuse/relationships |
|---|---|---|
| `components/BookingPage.tsx` | Consultation fields, local state, development mock, production POST, error/success display. | Receives `onBack`; used by App view switch. |
| `components/services/ServicePageLayout.tsx` | Shared service view: nav, hero, description, capabilities, process, portfolio placeholder, booking CTA, footer. | Receives `serviceType`, `onBack`, and `onOpenBooking`. |
| `components/services/serviceData.ts` | `ServiceType`, typed service model, and content for kitchens, media panels, interior decor. | Used by Services, App, and ServicePageLayout. |

## Helpers, styles, assets, and configuration

| Module | Responsibility |
|---|---|
| `lib/utils.ts` | Exports `cn`, joining class values with `clsx` and resolving Tailwind utility conflicts via `tailwind-merge`. Used by Navbar and Services. |
| `index.css` | Tailwind directives, global fonts/body/headings, scrollbar styling, custom utility classes. |
| `tailwind.config.js` | Source scanning, brand colors, font families, radial gradient utility. |
| `index.html` | Document shell, root element, manifest/favicon, external font connections, hero image preload, module entry. |
| `public/nirvananobg.png` | Local logo/favicon and manifest icon source. |
| `public/manifest.json` | Registered web-app manifest, including name, theme, orientation and icon entries. |
| `public/robots.txt`, `public/sitemap.xml` | Crawl directives and root/home-section URL listing. |
| `metadata.json` | Root metadata JSON; no import/reference to it was found. It duplicates some manifest/document copy and references icon paths not present in the source inventory. |
| `api/send-consultation.js` | Serverless handler for the Resend consultation email. |

## Dead or apparently unused implementation

- `Portfolio.tsx` defines `projects`, `Project`, and `PortfolioItem`, but the exported `Portfolio` function renders only a coming-soon panel and never uses the gallery. The related hover state/gallery code is currently unreachable from the page.
- `Box` is imported but unused in `Services.tsx`; `ArrowRight` is imported but unused in `ServicePageLayout.tsx`; several loop indices/parameters and the Vite config `mode` parameter are also unused.
- `metadata.json` is not referenced by source or `index.html`; the actual registered manifest is `public/manifest.json`.
- `RESEND_SETUP.md` and `SECURITY_AUDIT_REPORT.md` are informational docs, not runtime modules; parts are contradicted by current source.

