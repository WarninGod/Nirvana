# Architecture

## System shape

```text
Browser
  index.html -> index.tsx (React root, HelmetProvider, global SEO)
                    |
                    v
                  App.tsx (in-memory view state)
                    |
       +------------+-------------------+
       |                                |
 Home sections                    Booking/service views
 (props for navigation)           (components/services/*)
       |
       +-- static content and external image/font URLs

Production booking submit
BookingPage.tsx --POST JSON--> /api/send-consultation
                                  |
                                  +--> Resend SDK --email--> fixed inbox
                                       (RESEND_API_KEY)
```

## Frontend architecture

- Vite serves `index.html`, which mounts `index.tsx`.
- `index.tsx` creates a React root in `#root`, wraps the tree in `React.StrictMode` and `HelmetProvider`, renders the global `SEO` component, then renders `App`.
- `App.tsx` owns a `PageType` union and React `useState`; its values select the home composition, booking form, or one of three service-detail variants. Callbacks are passed to components to switch views. `AnimatePresence` and Framer Motion provide transitions.
- Home sections are composed from components in `components/`. Portfolio, craftsmanship, and wood sculptures are lazy-loaded with `React.lazy` and `Suspense`.
- Service content is static data in `components/services/serviceData.ts`; `ServicePageLayout.tsx` renders the matching content and navigation/booking callbacks.
- No shared client state library, URL router, or server rendering is configured. Form state is local to `BookingPage`.

## Backend and API communication

- `api/send-consultation.js` exports a Vercel-style Node handler. It sets CORS headers, accepts `OPTIONS`, rejects methods other than `POST`, checks for `name`, `email`, and `message`, and uses Resend to send one HTML-formatted inquiry email.
- The client uses `fetch('/api/send-consultation', ...)` only when `import.meta.env.DEV` is false. In Vite development, it waits briefly and marks the form submitted without making a network request.
- `RESEND_API_KEY` is read server-side from `process.env`; do not put it in a `VITE_` variable or client bundle.
- The Resend client is constructed at module load before the handler's missing-key check. The installed SDK throws from its constructor when no key is available, so an absent key may prevent the handler from loading and bypass its intended JSON 500 response. Hosting behavior was not runtime-tested.
- The endpoint has no application database or queue. Persistence, retry behavior, delivery guarantees, and provider-side retention are not defined by this repository.
- Vercel configuration declares Vite build/output and a catch-all SPA rewrite. Actual production function routing and provider delivery were not runtime-tested; deployment behavior beyond the config/source intent is UNKNOWN.

## Data, state, and caching

- Service text, portfolio placeholder copy, contact information, and form options are source constants.
- User-entered form fields live in React state until submitted; there is no local/session storage or other client persistence.
- No application data-fetching cache is configured. Browser/Vercel asset caching is configured in `vercel.json`.
- Static content is not loaded from a content management system.

## Database architecture

There are no database clients, schemas, models, migrations, or database queries in the project inventory. Do not infer persistence from the consultation form; it sends an email only.

## Authentication and permissions

No authentication or authorization mechanism is present. All displayed views are public. The API handler does not authenticate callers or apply user roles/permissions.

## Styling, design, and external services

- Tailwind theme colors and font families are declared in `tailwind.config.js`; global rules and a few custom utilities are in `index.css`.
- Google Fonts is linked from `index.html`.
- Hero, joinery, and portfolio images are loaded from Unsplash URLs in source; the local brand image is under `public/`.
- Resend is the only application server integration found. There is no Gemini/AI SDK or API request in the implementation.

## Build and deployment

- Vite development server is configured on port `3000`, listening on `0.0.0.0`.
- Production output is `dist/`; the build uses Terser, removes console calls/debuggers, and configures manual vendor chunks.
- `vercel.json` declares `npm run build`, `dist`, Vite framework, SPA rewrite, security headers, and cache rules.
- `tsconfig.json` enables TypeScript checking options but `npm run build` invokes Vite only, not `tsc`. There is no dedicated test, lint, or type-check script in `package.json`.

## Error handling and security observations

- The booking UI displays errors returned by the endpoint or thrown by `fetch`/JSON parsing.
- The API returns generic top-level errors for method, missing fields, configuration, and provider failure, but on provider failure includes the caught exception text in `details`.
- API HTML interpolates submitted values without escaping; this creates HTML injection risk in the received email.
- CORS allows any origin while also setting credentials true. No rate limiting, anti-abuse control, or server-side input length/format validation is present.
- The Vercel response headers set frame, MIME-sniffing, referrer, legacy XSS, and permissions policies; a Content-Security-Policy is not configured in the inspected file.
- The local `.env.local` file was deliberately not read. No secret values belong in this documentation.

