# Agent Memory

## Critical architecture facts

- Treat this as a Vite + React/TypeScript SPA. `App.tsx` switches among home, booking, and service views with React state; there is no router. Do not assume service/booking view names are URL paths.
- `components/services/serviceData.ts` is the source of truth for the three service-detail content variants and `ServiceType`.
- `components/BookingPage.tsx` mocks success in Vite development and sends a production JSON request to `/api/send-consultation`. A local success does not test the API.
- `api/send-consultation.js` sends one email via Resend; there is no application database or customer confirmation email.
- Server key name is `RESEND_API_KEY`, read by the API handler from `process.env`. Never place it in client-exposed `VITE_*` config or copy its value to docs/issues.
- The Resend SDK is instantiated at module scope before the missing-key check; its installed constructor throws if no key is available, potentially preventing the handler's configuration response from running.
- No authentication/authorization, persistence, content service, or admin UI has been found.

## Sensitive change boundaries

- `App.tsx`: view-state transitions and callback wiring affect all primary navigation and can expose invalid service keys if expanded without updating `ServiceType`/data.
- `components/BookingPage.tsx` and `api/send-consultation.js`: request schema and form validation must stay aligned; changes can affect lead delivery and error UX.
- `components/services/serviceData.ts`, `Services.tsx`, and `ServicePageLayout.tsx`: service IDs/data/rendering must remain aligned.
- `vercel.json` and `api/send-consultation.js`: deployment routing/function behavior must be validated together.
- `index.html`, `components/SEO.tsx`, `public/manifest.json`, `public/robots.txt`, and `public/sitemap.xml`: metadata and crawl behavior are spread across these files; keep canonical host/content/assets consistent.
- `.env.local`/deployment settings are secret-bearing. Do not inspect values unnecessarily, expose them, or commit them.

## Warnings for future agents

- Existing README, Resend setup guide, and security audit report contain stale or contradicted claims. Confirm behavior in source before reusing their instructions.
- The actual configured Vite development port is 3000, not the README's 5173.
- The registered manifest is `public/manifest.json`; root `metadata.json` appears unused.
- The home portfolio section, its unused component, and service project-preview sections have been removed; there is no `#portfolio` navigation anchor.
- The booking API currently trusts fields too much: escape HTML, validate server-side, limit abuse, and avoid returning raw exception details before production use.
- Local `.env.local` contents were not inspected and must not be copied into generated notes.
- No tests/lint/typecheck scripts are declared; Vite build alone is not a TypeScript type check.

