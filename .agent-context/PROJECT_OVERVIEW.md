# Project Overview

## What this project does

Nirvana Interiors is a React single-page marketing site for an interior-design and handcrafted decor business. It presents the studio's services, craftsmanship messaging, joinery, portfolio status, contact details, and a consultation request form. The consultation is not a calendar booking: it collects project details and, in production, asks a serverless endpoint to email the inquiry.

The public site content describes modular kitchens, media/TV systems, interior decor, bespoke furnishings, and handcrafted products. The portfolio pages currently show "Coming Soon" rather than a browsable project gallery.

## Objectives and features present in source

- Responsive dark-and-gold brand presentation, with motion effects.
- Home page sections for hero, services, craftsmanship, joinery/decor, portfolio, and contact.
- Three service-detail views, populated by local static data.
- Consultation form with a simulated success path during Vite development and an email API call in production.
- Basic document SEO tags, a public web manifest, robots file, sitemap, and Vercel deployment configuration.

The README mentions AI-powered consultation routing and confirmation emails. No AI integration or customer confirmation email is implemented in the inspected source.

## Technology stack

| Area | Implementation |
|---|---|
| UI | React 19, React DOM, TypeScript, functional components |
| Build/dev server | Vite 6 with `@vitejs/plugin-react` |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer; custom global CSS |
| Motion/icons | Framer Motion, Lucide React |
| Metadata | `@dr.pogodin/react-helmet` |
| Class utilities | `clsx`, `tailwind-merge`, combined by `lib/utils.ts` |
| Email | Resend SDK 6 in `api/send-consultation.js` |
| Hosting intent | Vercel configuration; Vite static output plus an `/api` handler |

Exact resolved dependency versions are recorded in `package-lock.json`; package version ranges are in `package.json`.

## Scope boundaries

- There is no database, ORM, migration, authentication, user account, admin interface, or persistent application state in the project source.
- Most content is embedded in components and `components/services/serviceData.ts`; it is not fetched from a content API.
- The only implemented application data request is the consultation POST, and its durable side effect is delivery through an email provider. Delivery and provider configuration were not exercised in this audit.
- Service and booking views are client-side state variants, not independently addressable page URLs.

## Main project files

- `App.tsx`: page-state selection and home section composition.
- `index.tsx`, `index.html`, `index.css`: browser entry, document shell, global styling.
- `components/`: home sections, booking form, metadata, and reusable service page layout.
- `components/services/serviceData.ts`: service view content and process data.
- `api/send-consultation.js`: email-processing endpoint.
- `lib/utils.ts`: Tailwind-aware class-name helper.
- `vite.config.ts`, `tailwind.config.js`, `tsconfig.json`, `postcss.config.js`, `vercel.json`: build, style, type, and deployment configuration.
- `public/`: static logo image, manifest, robots policy, and sitemap.

