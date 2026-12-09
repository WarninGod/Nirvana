# Route Map

## How to read this map

This project has no React Router or equivalent. The pathname remains the SPA entry URL while `App.tsx` switches views using local state. The view names below are not independently addressable URLs and are lost on refresh/direct-link navigation unless the application is changed.

## Browser views and hash anchors

| URL/state | Purpose and rendering | Data/API | Access and interactions |
|---|---|---|---|
| `/` with `currentPage = home` | Landing page rendered by `App.tsx`: `Navbar`, `Hero`, `Services`, lazy `Craftsmanship`, `WoodSculptures`, `Portfolio`, and `Contact`. The three lazy imports have a full-screen `LoadingFallback`. | Content is local constants; images/fonts include external Unsplash/Google Fonts resources. No app API or database read. | Public. Hash navigation targets `#home`, `#services`, `#craftsmanship`, `#sculptures`, `#portfolio`, and `#contact`. Booking buttons switch state to booking. Service cards switch to a service view. |
| `/` with `currentPage = booking` | `BookingPage.tsx`, selected from home/service callbacks. It renders context, form, validation feedback, and success view. | Form values are local React state. Production submits JSON to `POST /api/send-consultation`; development simulates success. No database. | Public. Back/success actions return to home. Inputs are name, email, project type, optional budget, and project details. `required` exists on name/email only. |
| `/` with `currentPage = service-kitchens` | `ServicePageLayout.tsx` with `serviceType="kitchens"` and content from `servicesData.kitchens`. | Static service hero, paragraphs, capabilities, and process. No API/database. | Public. Back returns home; Book and CTA open booking. |
| `/` with `currentPage = service-media-panels` | Same layout with `serviceType="media-panels"`. | Static service data. No API/database. | Same navigation and access as kitchens. |
| `/` with `currentPage = service-interior-decor` | Same layout with `serviceType="interior-decor"`. | Static service data. No API/database. | Same navigation and access as kitchens. |
| `/#privacy`, `/#terms` | Not pages. `Contact.tsx` prevents default link navigation and shows hard-coded browser `alert()` text. | No data/API/database. | Public; alert copy is not a full policy/terms page and has no separate route. |
| Other home hashes | Navbar and Hero links scroll to section IDs. `#craftsmanship` is present on both an `App.tsx` wrapper and the `Craftsmanship` section; `#sculptures` is on its wrapper. | No data/API/database. | Browser anchor navigation; no route transition. |

### Navigation destinations and dependencies

- Navbar links use home-section hashes; Hero's "View Projects" targets `#portfolio`, and the Contact section is targeted by `#contact`.
- Navbar/CTA, Hero, Contact, and service CTAs call callbacks from `App.tsx` to switch the in-memory view.
- The service cards use the `ServiceType` union and matching service IDs from `Services.tsx` and `serviceData.ts`.
- Booking back/success and service back controls return to the home state. No browser-history state synchronization is implemented.

## API route

| URL | Method(s) | Implementation | Data dependencies | Access |
|---|---|---|---|---|
| `/api/send-consultation` | `OPTIONS`, `POST`; other methods return 405 | `api/send-consultation.js` | Resend SDK and server environment variable `RESEND_API_KEY`; sends an email, not a database write | No authentication/authorization. API is intended for public form submissions. |

See [API_REFERENCE.md](./API_REFERENCE.md) for request/response details.

## Hosting fallback

`vercel.json` rewrites `/(.*)` to `/index.html` for SPA navigation and separately declares cache/security headers. Vercel function precedence/production behavior was not verified against a deployed project; whether all API requests reach the function under the deployed routing configuration is UNKNOWN pending deployment-level testing.

## Route-level known limitations

- No URL changes when switching among booking/service views; links cannot identify those states, refresh resets state, and browser back is not wired to the view state.
- SEO metadata is global and static; service/booking views do not set per-view title, canonical URL, or description.
- Sitemap lists the root and a subset of home hashes only; it does not list service/booking views (which are not real URLs).
- `#craftsmanship` is duplicated in the DOM, so anchor targeting is ambiguous.
- Portfolio and service portfolio previews intentionally render "Coming Soon"; the project data/gallery implementation in `Portfolio.tsx` is not connected to the visible component output.

