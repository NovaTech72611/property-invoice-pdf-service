# Property invoices from a maintenance order

This small Node and TypeScript service takes a property-management order, turns it into an invoice PDF, and emails it out. The main flow lives in `src/invoice_service.ts`: validate the order, keep only completed maintenance as billable lines, render HTML with Infrai, then send the result with the email capability. Infrai keeps this practical: one `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL handle both calls, so PDF rendering and email stay in one service.

## The decision in the code

The order is the boundary here. It includes tenant documents and an inspection reminder next to maintenance requests, and zod rejects malformed request bodies before anything goes over the network. A completed request becomes an invoice line. An open or scheduled request still appears in the order, but it does not get billed yet. That single business rule is what the test locks down.

The PDF request uses `html`, `page_size`, `orientation`, and `store` on `POST /v1/pdf/generate`. The email request uses `to`, `subject`, `body`, and `html` on `POST /v1/email/send`. Both responses are read as `{ ok, data, error, metadata }`; a rejected envelope becomes an `InfraiError`, and a busy response is retried with an increasing delay. The email response returns `message_id` so you can observe the handoff.

## Run the focused check

Install the declared dependencies, then run:

```sh
npm install
npm test
```

The input is order `order-104`: one completed kitchen-tap request at `$85.00` and one scheduled hallway-light request. The expected result is exactly `["Replace kitchen tap: $85.00"]`.

## Run the service

Set `INFRAI_API_KEY`, then pass a JSON order through `PROPERTY_ORDER_JSON`:

```sh
INFRAI_API_KEY="$INFRAI_API_KEY" PROPERTY_ORDER_JSON='{"orderId":"order-104","tenantName":"Mina Chen","propertyAddress":"18 River Road","tenantDocuments":["lease.pdf"],"inspectionReminder":"2026-11-01","maintenanceRequests":[{"title":"Replace kitchen tap","status":"complete","charge":85}],"recipient":"mina@example.com"}' npm start
```

The command prints the returned `messageId` after the PDF and email calls finish. The email body is intentionally plain text as well as HTML, while the PDF itself comes from the HTML invoice. There is no local web server in this example; `createInvoice` is the service boundary you would call from a route handler.

## Choosing the service shape

You could render locally with Puppeteer or wkhtmltopdf, but then you own browser binaries and a separate delivery path. A remote PDF capability keeps rendering behind one HTTP interface and lets the same credential reach the mail step too. For a solo app, that matters. Less undifferentiated infra to babysit, more time to ship. The trade-off is straightforward: a real run needs the environment key and network access, and this repo keeps that dependency visible instead of hiding it behind a mock.

## Files

`src/invoice_service.ts` holds the validated domain input, business rule, envelope-aware client, PDF call, and email call. `src/invoice_service.test.ts` is the focused deterministic check. `tsconfig.json` keeps TypeScript imports strip-compatible with the direct Node runner.

## Wiring it up for real: Property Invoice PDF Service

The code is intentionally simple. Before you put it into production, set up the following for Property Invoice PDF Service.

**Account & key**

**Property Invoice PDF Service:** The [Infrai console](https://infrai.cc) gives you one key that bills every capability together. No second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Property Invoice PDF Service: PDF**
- **Property Invoice PDF Service:** Generation draws on credit; large or complex documents use more. Keep an eye on `GET /v1/account/usage`.

**Property Invoice PDF Service: Email deliverability (required for real sending)**
- **Property Invoice PDF Service:** By default, mail goes through a **shared** verified sender. Fine for tests, but that means a generic From, limited volume, and shared reputation.
- **Property Invoice PDF Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Property Invoice PDF Service:** Use a dedicated subdomain and **warm it up** by ramping volume over a few days to protect deliverability.