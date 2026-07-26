# Security and Policy Controls

## Access

Demand Gen Uploader is an internal tool. Only authenticated employees and authorized contractors can access it.

Role checks are applied to mutation endpoints. Users can operate only within configured Google connections and synchronized customer accounts.

## Credentials and secrets

The application uses OAuth 2.0 credentials associated with its Google Cloud project and a developer token associated with the configured Google Ads manager account.

Secrets are encrypted at rest or mounted as server-side secret files. They are never embedded in the frontend, committed to source control, included in exports, or exposed to external users.

Logs never include:

- developer tokens;
- OAuth access or refresh tokens;
- OAuth client secrets;
- service account private keys;
- passwords;
- session cookies;
- complete authorization headers;
- temporary credential-bearing upload URLs.

## Campaign safety

- New campaigns are always created in `PAUSED` status.
- The imported value `ENABLED` is rejected or replaced with `PAUSED`.
- Real creation requires successful validation and explicit confirmation.
- Enabling campaigns is a separate manual and audited operation.
- Disapproved ads are not automatically resubmitted.
- Changes to text, URL, or media require a new plan and ordinary Google policy review.

## Policy boundaries

The application does not:

- create Google Ads accounts or manager accounts;
- invite or manage Google Ads users;
- manage billing, cards, payments, invoices, or billing profiles;
- automate or scrape the Google Ads user interface;
- reuse Google Ads browser cookies;
- cloak destinations or substitute approved content;
- bypass policy enforcement or account restrictions;
- automatically enable campaigns after review;
- expose the developer token to a third-party advertising platform.

## Data handling

The application stores only the information required to reproduce approved plans, prevent duplicates, reconcile uncertain requests, display results, and maintain an audit trail.

Uploaded media is checked for size, extension, MIME type, and supported metadata. Storage paths are protected against traversal, and application databases are not exposed publicly.

## Incident and audit support

Audit records include the user, timestamp, customer account, plan version, confirmation, Google service and method, request ID, operation count, latency, retry count, result, and redacted error details.

The operator can provide Google with request IDs, redacted logs, plan fingerprints, and private application screenshots when required for review or troubleshooting.

