# Database

## Database status

No database is implemented in this repository. The source inventory contains no database driver/client, ORM, schema, model, migration, seed, or query. There are no tables, columns, foreign keys, indexes, or database constraints to document.

The consultation endpoint sends an email with Resend. It does not insert or persist submissions in an application database. Provider-side email handling/retention is outside the repository and UNKNOWN.

## Application data sources

| Data | Source | Persistence |
|---|---|---|
| Service descriptions, capabilities, process steps | `components/services/serviceData.ts` | Static source constants |
| Service cards and project categories | `components/Services.tsx` | Static source constants |
| Portfolio teaser entries | `components/Portfolio.tsx` | Static source constants, currently not rendered by the visible portfolio section |
| Contact details and link targets | `components/Contact.tsx` | Static source constants |
| Consultation draft | `components/BookingPage.tsx` | Component-local React state; no browser storage |
| Consultation email | `api/send-consultation.js` | Sent through Resend; no application database write |

## Consultation data flow

1. `BookingPage.tsx` stores `name`, `email`, `type`, `budget`, and `message` in local state.
2. In Vite development mode it simulates a delay and marks success without sending or storing the form.
3. Otherwise it serializes the form object as JSON to `POST /api/send-consultation`.
4. The handler requires truthy `name`, `email`, and `message`; it does not require `type` or `budget`.
5. The handler passes data into a Resend email's subject/reply-to/HTML and sends it to a fixed recipient configured in source.
6. It returns a JSON result to the client, which renders either success or an error.

## Constraints and gaps

- The HTML form requires name and email at the browser level, but does not mark project details as required; the server does require a non-empty message. This can yield a server 400 for a form that passes browser validation.
- The endpoint checks required-field presence only. It does not validate field types, email format, lengths, or allowed project types.
- No transactional persistence, deduplication, retry, audit trail, or submission status exists in application code.
- Do not describe the email provider's internal storage as an application database.

