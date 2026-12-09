# Development Guide

## Requirements and setup

- `README.md` states Node.js 18+ and npm or Yarn. `package.json` does not declare an `engines` range; the supported/tested runtime is therefore not independently specified in package metadata.
- Install from the lockfile with `npm ci` (or use the package manager selected by the team and keep the lockfile consistent).
- Create a local `.env.local` from `.env.local.example` and set `RESEND_API_KEY` before loading the server email handler. The booking UI's Vite development mock does not exercise that handler. Never expose the key through a `VITE_` variable or commit it.
- The repository `.gitignore` currently ignores `.env`, `.env.local`, and `.env.*.local`.

## Commands declared in `package.json`

| Command | Behavior |
|---|---|
| `npm run dev` | Start Vite; `vite.config.ts` sets port 3000 and host `0.0.0.0`. |
| `npm run build` | Create production static output in `dist` using Vite/Terser. |
| `npm run preview` | Preview the built Vite site locally. |

No `test`, `lint`, or `typecheck` script is declared. `npm run build` does not invoke `tsc`; run `npx tsc --noEmit` separately when the toolchain is installed and project type-checking is required. Existing CI configuration was not found in the project file inventory.

## Consultation development behavior

The booking UI intentionally takes a mock path under `import.meta.env.DEV`: it logs the entered form object in the browser console, waits, then displays success. It does not call `/api/send-consultation`; a green success screen in local Vite is not evidence that the endpoint or Resend works.

The serverless API expects `RESEND_API_KEY` in its server environment. `RESEND_SETUP.md` is stale in places; compare actual behavior with `api/send-consultation.js` before relying on its sender, recipient, or testing instructions.

## Source conventions

- React function components with TypeScript and hooks.
- Tailwind utility classes and theme tokens from `tailwind.config.js`; global CSS lives in `index.css`.
- Framer Motion is used for transitions/scroll effects; Lucide React for icons.
- Shared class composition uses `cn` from `lib/utils.ts`.
- Service variants are represented by `ServiceType` and `servicesData` in `components/services/serviceData.ts`.
- Navigation callbacks are passed down from App; there is no URL router.

## Build/deployment

- Vercel config calls `npm run build`, publishes `dist`, applies a catch-all route to `index.html`, and defines headers/cache rules.
- Configure `RESEND_API_KEY` as a server environment variable in the deployment platform; do not put actual values in repository documentation.
- Verify API function routing separately from SPA fallback on the deployed target; this was not confirmed by static inspection.
- Static assets in `public/` are copied to the build output. External Unsplash and Google Fonts requests require network access at runtime.
- The workspace contains an existing `dist/` output and ignored `.vercel/` local project-link metadata. They are generated/local state rather than authored application source; the project-link values were not copied into these docs, and the freshness of the existing build output is UNKNOWN.

## Audit validation status

At the time of this audit, `node`, `npm`, and `git` were not available through the command-shell PATH, and no Node executable was found at the checked common install paths. Attempts to run the project-local `tsc.cmd --noEmit` and `vite.cmd build` shims both failed because `"node" is not recognized`; therefore type-check/build results are unavailable. The build attempt targeted a temporary output directory and did not produce output. No dependencies were installed. There is no test/lint script to run in `package.json`.

Static inspection and documentation cross-checks were completed. The inability to execute build/type/test checks means compile-time and runtime behavior remain unverified; see `ISSUES_AND_TODO.md` for findings and deployment questions.

