**Sprint 3** covered billing and payments (Module 3), plus the PayMongo test-mode gateway inside the same sprint:

* Bills from subscriptions — a staff or admin action that generates monthly bills for active subscriptions for a billing period, idempotent so the same subscription and period can never be billed twice.
* Manual payments — staff or admin records a payment on a bill (amount, method, date, reference), validated so the amount is above zero and never more than the remaining balance, posted inside a database transaction, with an idempotency key so a double-click or double-submit cannot post twice.
* Billing pages — a themed /billing list for staff, admin, and manager, a bill detail page with payment history and a payment form, and the customer's own bills view under their existing My Bills navigation.
* Role rules — the Sprint 1 access table applied on the server: staff and admin write, manager read-only, customer own bills only, technician no access.
* PayMongo, test mode only — a bill gets a test PayMongo payment link, paid with GCash test money. The webhook verifies the PayMongo signature before posting, records the payment idempotently by PayMongo payment ID, updates the bill balance, audits it, and triggers the Module 10 auto-reconnect hook — logged for now, since real provisioning is Sprint 7 work.
* Database change, additive only — the planned v6 gateway fields on payments, nothing renamed, nothing dropped.

Out of scope: live PayMongo, real money, scheduled automatic monthly bill generation (generation stays a staff action), and agent or remittance grouping.

**Database change**

One migration, on payments only (~/workspace/jilltek_db/jilltek_db_sprint3_gateway.sql, run in phpMyAdmin first):
* payment_method ENUM gained Agent and Online — the v5 enum had neither, so those inserts would have failed.
* idempotency_key VARCHAR(100) NULL with a UNIQUE index.
* gateway VARCHAR(20), gateway_reference VARCHAR(100) with a UNIQUE index, gateway_status VARCHAR(50).
The migration was verified in the live database on 2026-11-05: all four new columns present. Bills themselves needed no change — Sprint 3 uses the existing v5 bills table and the v_bill_balances view, where paid and balance amounts are computed, never stored.

**Role rules**
The access table approved in Sprint 1 was enforced on the server, not just by hiding navigation links:

Role
Billing in Sprint 3
Admin
Full access — generate bills, record payments, create PayMongo links

Manager
Read-only — bills list and bill detail, no generate form, no payment form

Staff
Full access — generate bills, record payments, create PayMongo links

Technician
No access to billing at all

Customer
Own bills only, under My Bills

What was built
**API (Laravel, C:\xampp\htdocs\jilltek)**
Four controllers, written in the same DB-facade style as the Sprint 1 and 2 controllers, with audits written directly into activity_logs using only the columns that exist there:

* BillController.php — list (joins subscriptions, customers, plans, and v_bill_balances; customer role scoped to their own rows; search by name or username; status filter; paginate 25), show (bill plus its payments), and generate (for each Active subscription, skip it if a bill already exists for that subscription and period, otherwise insert one at the plan's monthly price — times twelve for Annual billing — with one BILL_GENERATED audit row per bill).
* PaymentController.php — record a payment: validates the amount and method, checks the idempotency key first (a repeat submit returns the original payment with duplicate: true instead of a second row), refuses overpayment with a 422, inserts inside a transaction, flips the bill to Paid when the balance reaches zero and Partially Paid otherwise, and writes a PAYMENT_RECORDED audit row.
* PayMongoController.php — create a test payment link for a bill: refuses fully-paid bills and balances under ₱1.00, returns a 500 if the secret key is not configured, and otherwise posts to PayMongo and returns the link URL, link ID, and reference number. No payment row is created at link time.
* PayMongoWebhookController.php — the public webhook endpoint: returns a 500 if the webhook secret is unset, rejects missing or invalid signatures with a 401 before doing anything else, processes only the link.payment.paid event, finds the bill from metadata.bill_id, records the payment exactly once by PayMongo payment ID (a repeated delivery returns an already-recorded response), caps the amount at the remaining balance, and logs the Module 10 auto-reconnect hook instead of provisioning anything.

Routes, inside the existing auth:sanctum group: GET /bills, GET /bills/{id}, POST /bills/generate, POST /bills/{id}/payments, POST /bills/{id}/paymongo-link. Outside the group, public and in api.php rather than web.php so there is no CSRF check: POST /webhooks/paymongo.

**PayMongo design (verified against PayMongo docs before building)**
* The new Payment Links API, POST https://api.paymongo.com/v1/payment_links — the legacy /v1/links endpoint is deprecated. Top-level fields, not data.attributes: amount in centavos (minimum 100, which is ₱1.00), currency "PHP", description, remarks, and metadata, with the bill ID travelling in metadata.bill_id so the webhook can find the bill. The response's data.url is the shareable link and data.reference_number is PayMongo-generated. Auth is HTTP Basic with the secret key as the username.
* The webhook subscribes to link.payment.paid only. The Paymongo-Signature header carries t (timestamp), te (test signature), and li (live signature); verification is HMAC-SHA256(secret, t + '.' + raw_body) compared with hash_equals against te in test mode, checked against the raw request body before any processing.
* The webhook needs a public URL — PayMongo cannot reach http://localhost:8000. The test plan is ngrok http 8000 with the webhook URL registered in the PayMongo Dashboard (the free ngrok URL changes on every restart, so it has to be re-registered). Keys go only in the Laravel .env as PAYMONGO_SECRET_KEY and PAYMONGO_WEBHOOK_SECRET, never in git; config/services.php gains the paymongo entry.

* Web app (Next.js, C:\xampp\htdocs\jilltek-web)

Themed pages in the same Sidebar shell as Sprints 1 and 2:
* /billing — the bills list, with a generate form (staff and admin only, defaulting to period 2026-11-01 to 2026-11-30, due 2026-11-15), search plus status filter, and pagination. For a customer the title becomes "My Bills" and the list is their own bills only.
* /billing/[id] — the bill detail: header with totals, a payment form (staff and admin only, with a fresh idempotency key per submit), a PayMongo test-mode card with a "Create test payment link" button, and the payment history with Manila-time dates.

**What was proven**

**API checks (PowerShell, 2026-11-05)**

* Generate, first run: created 398 bills, skipped 5, out of 403 active subscriptions. The 5 skipped already had a November bill — the guard working, not an error.
* Generate, second run: created 0, skipped 403. No duplicate generation.
* Partial payment and double-submit: staff recorded a ₱500 Cash payment on bill #898 (Ramon Aguilar, Premium 200 Mbps, ₱1,999.00) and got payment id 351. Repeating the submit with the same idempotency key test-001 returned the same payment id 351 — no second row. The bill became Partially Paid with a ₱1,499.00 balance.
* Overpay refused: a ₱2,000 payment on the same bill was denied with a 422.
* Customer scoping: jorge.soriano's GET /bills returned exactly 2 rows, both his own — including the pre-existing seed bill #6, ₱1,549.00, status Overdue.
* Denials: tech1 GET /bills was denied with a 403, and a manager POST payment was denied with a 403.

**Browser checks**

* Staff /billing list: the generate card and the full bills table render, with bill #898 showing Premium ₱1,999.00, Paid ₱500.00, Balance ₱1,499.00, Partially Paid.
* Staff bill #898 detail: header totals, the payment form, the PayMongo test-mode card, and the payment history showing the ₱500.00 Cash payment from 2026-11-05 18:32:02.
* Customer My Bills (jorge): the "My Bills" title with the own-only note, and exactly two rows, both Jorge Soriano — #665 Standard 100 Mbps ₱1,499.00 Unpaid, and #6 ₱1,549.00 Overdue. Nothing else.
* Technician /billing: "Access denied for your role." with no bill rows.
* Manager /billing: the bills list loads with no generate form. On bill #898 the detail shows the bill and its payment history with no "Record a payment" form, and the PayMongo card appears without a create-link button.

**Audit log**

In /audit-logs, both Sprint 3 audit actions are present: PAYMENT_RECORDED at 2026-11-05 18:32:02 by staff1 ("Recorded payment of 500 (Cash) on bill #898; remaining balance 1,499.00.") and BILL_GENERATED rows at 18:31:02 by staff1, one per subscription (period 2026-11-01 to 2026-11-30, amount 1999.00).

**What went wrong along the way**

Sprint 3's build was straightforward; landing it in the browser was not. Each of these is recorded here because the same traps will come back in later sprints:
* Routes were never saved. route:list --path=bills came back empty because the route lines were never added to routes/api.php, even though the imports were there. The full file was re-delivered and saved.
* Controllers were never saved. route:list then threw a ReflectionException naming BillController — the controller files themselves were never saved. All four were re-delivered as full files, after which the route list showed all five bills routes plus the webhook route.
* The first generate failed because php artisan serve was not running and the test token was a placeholder string from a message, not a real token. Both were fixed by running serve in its own terminal and logging in for a real token.
* The API crashed instead of returning a 401. A browser tab to /api/bills without a token returned a 500: "Route [login] not defined." Laravel's default guest redirect tries to build a login URL that does not exist, and the shouldRenderJsonWhen setting in bootstrap/app.php could not help because the exception is thrown while building the redirect. The fix, delivered as a full bootstrap/app.php, sets redirectGuestsTo(fn () => null) and renders a clean {"message":"Unauthenticated."} 401 for AuthenticationException on api/*. The tab test then returned the clean 401.
* The billing pages called the wrong address. /billing kept showing "Could not load bills." The serve log gave it away: other pages logged /api/me, /api/customers, and /api/plans, while the billing pages logged /me with no /api prefix. NEXT_PUBLIC_API_URL is the bare base http://localhost:8000 and the shared apiFetch adds /api itself; the new pages assumed /api was already in the address. They were fixed to append /api only when it is missing, so they work with either value.
* The login page had the opposite bug. It asked Laravel for api/api/login — one /api too many, because it appends /api to an address that already ends with it (the .env.local value had been changed to include /api during the billing fix). It was fixed with the same robust address construction, and its redirect was changed from router.push("/dashboard") to window.location.href = "/dashboard" after the router push failed to navigate.
* The shared lib/api.ts had the same double-/api problem. It reads the raw env value as API_URL and does fetch(${API_URL}${path}) with no /api added, while pages pass /api-prefixed paths — so once .env.local ended with /api, every apiFetch call doubled it and the dashboard, customers, and plans pages all broke. The fix strips a trailing /api from the base in lib/api.ts, so it works with either env value. The lesson for later sprints: every caller in this codebase must tolerate the env value with or without /api, because the two styles are now both in use.
* The logo filename on disk is jillteklogo.png, not jilltek-logo.png. A login-page edit changed the image source to the hyphenated name and the logo disappeared. The file in jilltek-web/public/ is the no-hyphen name, which is what the form and the sidebar both use now.
* My Bills linked to a route that does not exist. The sidebar's My Bills item pointed at /my-bills, which 404s. Its href was changed to /billing — no new page was needed, since /billing already serves customers as "My Bills".
The manager had no Billing link. The Billing nav item's roles excluded manager, even though the API allows manager read-only. "manager" was added to the item's roles.

**Known gaps and notes**

* The PayMongo test payment is the one open item. As of 2026-11-05 23:33, PayMongo's sign-up page reads "New sign-ups are on pause while we upgrade", so no new account — and therefore no test keys — can be created. The end-to-end test (sign up, keys in .env, config/services.php entry, restart serve, create a test link from a bill, pay with GCash test, webhook posts exactly once, resend the webhook from the PayMongo dashboard and confirm still exactly one payment) waits on sign-ups reopening. Ronald was advised to leave his email on that page for notification. Nothing in the PayMongo code is known to be broken; it simply has never run against live PayMongo test keys.
* The webhook still needs ngrok for its test. The webhook URL must be public; ngrok http 8000 is the plan, and the free ngrok URL has to be re-registered in PayMongo on every restart.
Subscription status editing is not on the customer detail page as delivered. The detail page shows subscriptions but has no control to change a subscription's status. The update route PUT /subscriptions/{id} is now known to exist in routes/api.php, so it can be built if asked for.
* The three plans are sample data. Basic, Standard, and Premium are placeholders with sample names, speeds, and prices until the real Jilltek plan names and prices replace them.

**What Sprint 3 did not do**

No live PayMongo, no real money, no card data stored.
No scheduled automatic monthly bill generation — generation stays a staff action.
No agent or remittance grouping.
No tickets, technicians, or scheduling — that is Sprint 4.
No notifications, network monitoring, or service control — those belong to Sprints 5, 6, and 7.
No real MikroTik provisioning — the auto-reconnect hook is logged only.

**Bottom line**

Sprint 3 gave Jilltek working billing: idempotent monthly bill generation, validated manual payments with double-submit protection, themed billing pages, server-enforced role rules, and an audit trail — all proven through the API and in the browser, with the role table complete (staff writes, manager reads, customer sees only their own bills, technician sees nothing). The single unfinished piece is the PayMongo test payment, blocked by PayMongo's own sign-up pause rather than by anything in the system. When sign-ups reopen, that test is the last step before Sprint 3 is fully closed and Sprint 4 (tickets, technicians, scheduling) can start.