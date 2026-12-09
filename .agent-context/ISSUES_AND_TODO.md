# Issues and TODOs

Findings below are based on source inspection. They have not been fixed as part of this documentation-only audit. Severity indicates likely impact, not a claim that exploitation or production failure was reproduced.

## High priority

1. **Unescaped user input in email HTML (security).** `api/send-consultation.js` interpolates name, email, type, budget, and message directly into HTML. An attacker can submit markup that changes the email content or introduces active HTML in clients that render it. Escape user-controlled HTML and validate values before composing the message.
2. **Public endpoint has no abuse controls or meaningful validation.** No rate limit, bot control, field-size limits, schema validation, or email-format validation exists server-side. The endpoint can be called without using the UI and may be abused to trigger provider sends.
3. **Server exception details are returned to API callers.** The 500 response includes provider/runtime exception text in `details`. Keep diagnostics server-side and return a stable generic error to callers.
4. **No production-level API/deployment verification.** The development path bypasses the endpoint entirely. The Vercel SPA rewrite and `/api` handler relationship, environment configuration, and real provider delivery have not been verified against a deployment.
5. **Missing-key guard may be unreachable.** `Resend` is instantiated at module scope before the handler's `RESEND_API_KEY` check. The installed SDK throws during construction when the key is absent, which can fail function initialization before the handler returns its intended JSON configuration error. Confirm with the deployment runtime and consider initializing after validating configuration.

## Medium priority

6. **Form validation mismatch.** Name/email are required in HTML; message is not, but API requires it. Add a client requirement and consistent server validation. Type and budget are optional according to current endpoint behavior.
7. **View state is not represented in URL/history.** Booking and service views all retain the same pathname; refresh/share/direct entry loses the view and browser back does not switch the state. This also constrains per-view SEO.
8. **CORS configuration is overly broad/inconsistent.** API combines `Access-Control-Allow-Origin: *` with credentials true and advertises more methods than it handles. Current same-origin fetch does not need broad cross-origin access; narrow the policy if cross-origin access is not intended.
9. **Accessibility gaps in form/navigation and dormant gallery code.** Form labels are not programmatically associated with inputs; no explicit `aria-live` is set for submission status/errors. If the currently unused portfolio gallery is reconnected, its hover-driven overlay also needs keyboard interaction. Review focus visibility, reduced-motion behavior, and mobile menu keyboard behavior.
10. **Contact legal copy is only an alert.** Privacy and Terms links display hard-coded short statements via `alert()` and do not point to actual policy/terms pages. The privacy statement makes a compliance claim not substantiated by implementation.
11. **Global static SEO for all view states.** `SEO` renders one static set of metadata. Service content is not represented in metadata; booking/service states have no unique canonical/title.
12. **Static asset/metadata drift.** `metadata.json` appears unused and references `/icons/icon-192x192.png` and `/icons/icon-512x512.png`, which are absent from the source inventory. The registered `public/manifest.json` instead points to the root logo image. Confirm the intended metadata source and installable icon assets.
13. **Conflicting/inaccurate project documentation.** README claims port 5173 (Vite config sets 3000), `VITE_RESEND_API_KEY` (server handler reads `RESEND_API_KEY`), AI routing, and confirmation emails (not implemented). `RESEND_SETUP.md` describes an old sender/recipient and a TypeScript endpoint path that do not match current source. `SECURITY_AUDIT_REPORT.md` claims missing env ignores, Gemini key exposure, and unconditional logging that are not present in current inspected source; its warnings should not be treated as current evidence.

## Lower priority / maintenance

14. **Portfolio implementation is dead/incomplete.** Exported component renders "Coming Soon"; the local project array and `PortfolioItem` gallery are not used. Either connect verified project data or remove the abandoned implementation when product direction is clear.
15. **No tests, lint, or explicit type-check scripts.** `package.json` exposes dev/build/preview only. Vite build transpilation is not a TypeScript type check.
16. **No dedicated error/empty states for remote imagery.** Unsplash assets are hard-coded external dependencies without fallback; network failure can leave empty/unstyled visual regions.
17. **Markup/anchor consistency.** `index.html` contains a duplicate closing `</html>` tag. The `craftsmanship` anchor ID occurs on both a wrapper in App and the inner section.
18. **Potential stale content.** The sitemap includes only root and some fragment URLs, while app view states are not URLs; its `lastmod` values are hard-coded. Home copy and the footer year are also static and require maintenance.
19. **Unused symbols and imports.** See `COMPONENT_MAP.md`; remove only after confirming intended future use.

## Existing audit findings checked against source

- `.gitignore` includes `.env`, `.env.local`, and `.env.*.local` ignore rules.
- `vite.config.ts` does not define or expose a Gemini/API key.
- API console messages are inside development checks; BookingPage does not have the previously described unconditional error logging or `any` catch type.
- The API still has security/validation concerns listed above. These conclusions are static source review, not a penetration test.

## Not verified

- Live Vercel function routing, configured environment values, production build/deployment, actual Resend success/failure, rate behavior, image availability, user traffic, and legal/compliance correctness.
- Whether dead portfolio code, root `metadata.json`, or README inaccuracies are intentional or part of upcoming work.

