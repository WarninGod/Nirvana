# User Flows

## 1. Explore the home page

1. Browser loads `index.html`; `index.tsx` mounts the app and global SEO metadata.
2. `App.tsx` renders Navbar, Hero, Services, and Contact directly; Craftsmanship, WoodSculptures, and Portfolio are lazy imports inside Suspense boundaries.
3. Section content comes from component literals/static service data. Images and fonts are retrieved from external URLs; no content API or application database is involved.
4. Navbar and hero links use document hash anchors. CTA buttons invoke callback props and change App's local `currentPage` state.
5. No loading/error UI exists for ordinary static images, fonts, or static content. Lazy module boundaries show a generic full-screen "Loading..." fallback.

## 2. Explore service details

1. User activates one of the three service cards in `Services.tsx`.
2. The card calls `onExplore(serviceId)`; `App.tsx` scrolls to the top and sets `currentPage` to a service state.
3. App renders `ServicePageLayout` with the selected `ServiceType`.
4. The layout looks up local `servicesData[serviceType]`, then renders hero, paragraphs, capabilities, and process steps. Its portfolio area is a static "Coming Soon" panel.
5. Back returns to the home state; Book/CTA switches to booking.
6. No URL/history update or network/database request occurs. Refreshing loses this view state.

## 3. Submit a consultation

1. User opens the booking form from Navbar, Hero, Contact, or a service CTA.
2. `BookingPage.tsx` initializes local state: name, email, project type, budget, and message. Form inputs update that React state.
3. Browser-level required validation applies to name and email; email input uses `type="email"`. Project details are not marked required by the HTML form.
4. On submit, the handler sets submitting state and clears the displayed error.
5. In Vite development, the UI logs the form object in the browser console, waits 1.5 seconds, then displays success without calling the API. This is a mock, not a verified email test.
6. In a production build, client sends JSON to `/api/send-consultation`.
7. The API checks name/email/message truthiness and presence of `RESEND_API_KEY`, then sends a single Resend email. No database write or customer confirmation is in the flow.
8. The endpoint returns JSON; client displays the success panel for an OK response or displays an error for failures.
9. Back from the form or success state returns home. Form data does not persist after leaving/unmounting the page.

### Important edge cases

- Empty message passes browser form constraints but fails server required-field validation (400); because development mocks the API, this mismatch appears only when the production path is exercised.
- Non-JSON server responses cause `response.json()` to throw and become a generic displayed exception message.
- Provider exception text is returned by the API in `details`; BookingPage currently displays only `data.error` for non-2xx responses.
- Missing/invalid server environment, provider rejection, and actual delivery are not tested by the development mock.

## 4. Contact the studio outside the form

1. User scrolls to Contact.
2. Email opens `mailto:`.
3. Instagram opens an external site in a new tab. No phone numbers or phone-linked messaging links are published.
4. Privacy and Terms anchors prevent navigation and show hard-coded `alert()` content; these are not dedicated legal pages.

## 5. Deployment/request path

1. Vercel config describes a Vite build to `dist` plus a catch-all SPA rewrite.
2. The API file is intended to expose `/api/send-consultation` and reads `RESEND_API_KEY` server-side.
3. Exact function/rewrite precedence and live Resend delivery require deployed testing and remain UNKNOWN from static source inspection.

