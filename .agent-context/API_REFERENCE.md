# API Reference

## `POST /api/send-consultation`

**Implementation:** `api/send-consultation.js`  
**Purpose:** Send an inquiry email using Resend. This endpoint does not store a row in a database and does not send a customer confirmation email.

### Request

- Content type used by the frontend: `application/json`.
- Example shape (values illustrative):

```json
{
  "name": "Example Name",
  "email": "person@example.com",
  "type": "Residential",
  "budget": "Optional range",
  "message": "Project details"
}
```

`name`, `email`, and `message` must be truthy. `type` and `budget` are optional in server validation. The UI offers `Residential`, `Commercial`, `Bespoke Art`, and `Other`; the API does not enforce this set.

### Responses

| Status | Body shape | Trigger |
|---|---|---|
| 200 | `{ "success": true, "id": "<provider id>", "message": "Consultation request sent successfully" }` | Resend call resolves; `id` is optional-chained from its result and can be undefined. |
| 400 | `{ "error": "Missing required fields" }` | One or more required fields are missing/falsy. |
| 405 | `{ "error": "Method not allowed" }` | Method is not `POST` or `OPTIONS`. |
| 500 | `{ "error": "Email service not configured" }` | Intended handler response if the `RESEND_API_KEY` check runs and finds no key. However, the Resend client is constructed at module load before the handler; the installed SDK throws if no key exists, which may prevent this handler response from being reached. The hosting platform's initialization response is UNKNOWN. |
| 500 | `{ "error": "Failed to send email", "details": "<exception text>" }` | An exception occurs during handler processing/provider request. Exception details are returned to the caller. |

An undefined/malformed body can fail during destructuring and be converted to the generic 500 response. Runtime body parsing is delegated to the hosting platform and was not verified locally. A missing key can also throw during module initialization, outside the handler's `try/catch`.

### `OPTIONS`

The handler answers `OPTIONS` with status 200 and an empty body. It sets:

- `Access-Control-Allow-Origin: *`
- `Access-Control-Allow-Credentials: true`
- Allowed methods: `GET,OPTIONS,PATCH,DELETE,POST,PUT`
- A broad list of allowed request headers

The configured wildcard origin and credentials combination is not accepted by browsers for credentialed CORS requests. The current frontend's `fetch` does not request credentials and uses a same-origin relative URL.

### Authentication, authorization, and validation

- No authentication, authorization, CSRF check, rate limit, anti-bot measure, or caller permission check is implemented.
- Only truthy presence of three fields is validated. No schema/type/length/format validation is performed.
- Email HTML includes submitted values interpolated directly without HTML escaping; crafted content may alter the email markup.
- The provider key is read from server-side `process.env.RESEND_API_KEY`; no value is included here.

### Client behavior

`BookingPage.tsx` calls the endpoint only in production builds. During Vite development it simulates a successful submission after a delay; therefore local development does not verify endpoint availability, validation, or Resend credentials.

The client always attempts `response.json()`. A non-JSON response will throw and be displayed as a caught error. It displays the `error` field for non-2xx JSON responses.

### Other methods

`OPTIONS` is supported as above. Every method other than `POST` and `OPTIONS` gets 405. No other API endpoint is present in the source inventory.

