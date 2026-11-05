It added the core subscriber records to the Jilltek system — customers, internet plans, and subscriptions — on top of the login, role guard, and audit logging built in Sprint 1. Before Sprint 2 the system could tell who you were and what your role allowed; after Sprint 2 it has real customer and plan data to work with, which billing and the later sprints depend on.
Ronald approved the Sprint 2 plan on 2026-11-04. The build and its close-out checks finished on 2026-11-05.
Scope

Sprint 2 covered three linked pieces:
Customers — customer records that staff and admin can create and edit, and that a customer account can be tied to.
Internet plans — the plan catalog (name, speed, monthly price, description, active/inactive status) that subscriptions are sold from.
Subscriptions — a customer's enrollment on a plan, with its dates, billing cycle, and status joining the customer record to the plan record.
Role rules from Sprint 1 applied throughout, audit logging covered creates and edits, and the Next.js pages were delivered in the themed shell rather than the plain Sprint 1 styling.

Database change
Only one part of the planned v6 changes was taken in this sprint: Point-to-Point Protocol over Ethernet (PPPoE) fields on subscriptions.
subscriptions gained a PPPoE username and a PPPoE profile.
The rest of the v6 additions were deferred to their own sprints.
The change was delivered as two additive, idempotent ALTER statements, so it could be re-run safely and renamed or dropped nothing.
PPPoE in Sprint 2 is stored text only. No real MikroTik provisioning happens yet — that is Sprint 7 work.

Role rules
The access table approved in Sprint 1 was enforced on the server, not just by hiding navigation links:
Role
Customers and plans in Sprint 2

Admin
Full access, including create and edit

Manager
Read-only — lists and details, no forms or actions

Staff
Full access, including create and edit

Technician
No access to customers or plans

Customer
Own record only

What was built in the web app
All pages reuse the themed shell: the dark navy and cyan design, the transparent Jilltek logo, and the Sidebar component. Role-filtered navigation lives in components/Sidebar.tsx — an earlier instruction to edit the dashboard page's navigation list was obsolete and was not applied.
/customers — the customer list, with the sidebar highlighting Customers correctly once the route was real.
/customers/new — the new-customer form, in the themed design.
/customers/[id] — the customer detail page, showing the customer's information and a subscriptions table that joins each subscription to its plan. The page builds as a partial prerender: a static shell with the dynamic content streamed in.
/plans — the plan catalog table, with a new-plan form and Edit and Deactivate/Activate actions for roles allowed to write.
Role-aware dashboard — each role lands on its own dashboard instead of a shared customer view: a Technician Dashboard for technicians and a Customer Dashboard for customers, each with its own sidebar.

What was proven
**Admin** checks
The themed detail page worked end to end for a real test customer, Pitok Batolata: Pending status, Residential type, Mambajao area, and a "Subscription created." confirmation. The subscriptions table showed the plan join working — Basic 50 Mbps at ₱999.00, monthly, Active, for 2026-11-05 to 2026-11-30 — with the PPPoE username shown and the profile correctly blank.
The themed /plans page showed all three sample plans with descriptions: Basic 50 Mbps at ₱999.00, Standard 100 Mbps at ₱1,499.00, and Premium 200 Mbps at ₱1,999.00.
Customer editing, plan status changes, and audit behavior passed the admin section of the close-out.

**Manager** checks (read-only)
On /plans, a manager saw the plan table with no Actions column and no new-plan form.
On a customer detail page — Antonio Abad, with a Basic subscription from 2026-02-01 — a manager saw no edit-customer form.
Manager navigation was correctly limited to Dashboard, Customers, Plans, Reports, and Audit Logs.
Denial checks (no data leaked)
Each check was a direct visit to the address, not a click through the sidebar:
Check
Result

**Technician** opening /plans
"Access denied for your role." — headers only, no plan rows
Customer opening /plans
"Access denied for your role." — headers only, no plan rows
Technician opening another customer's detail
"Access denied for your role." — no customer data, no edit form

**Customer **opening /customers/502, another customer's record
"Access denied for your role." — no customer data

**Staff** opening the themed /audit-logs
"Access denied for your role." — no audit rows
The customer's own record, /customers/6 for jorge.soriano, still opened normally — the control that proves the denial is about whose record it is, not a broken page. An earlier test that showed "Could not load customer." was traced to a non-existent customer ID, not a fault in the guard.

Build
The production build passed after a Suspense fix: 11 of 11 static pages generated, with /customers/[id] shown as a partial prerender, as intended.
Known gaps and notes
Subscription status editing is not on the detail page as delivered. The detail page shows subscriptions but has no control to change a subscription's status. Adding it needs the exact subscription update route confirmed first.
The three plans are sample data. Basic, Standard, and Premium are placeholders with sample names, speeds, and prices until the real Jilltek plan names and prices replace them.
The Basic plan status changes were deliberate. Ronald deactivated Basic himself during testing and later reactivated it on purpose. Basic is Active, so new Basic subscriptions are allowed; existing Basic subscriptions were never affected either way.
One cosmetic note remains on denied pages. A technician or customer denied on /plans can still see a placeholder note naming the sample plans. It shows no speeds, prices, or records, so it is not a data leak.

What Sprint 2 did not do
No billing or payments — that is Sprint 3.
No PayMongo or online payment work.
No real MikroTik provisioning — PPPoE values are stored text only.
No tickets, scheduling, reports, or network device work — those belong to later sprints.

Bottom line
Sprint 2 gave Jilltek its subscriber foundation: customers, plans, and subscriptions with PPPoE fields, managed through themed pages, guarded by the Sprint 1 role rules on the server, and audited on create and edit. With the admin, manager, and denial checks all proven and the build passing, Sprint 2 is closed and Sprint 3 (billing and payments) can build on it.