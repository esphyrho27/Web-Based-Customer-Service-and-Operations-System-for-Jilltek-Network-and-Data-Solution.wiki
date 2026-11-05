It turned the basic login built in Sprint 0 into a guarded, audited system: a server-side role guard enforcing the approved access table, a Next.js auth shell, and audit logging for sign-in events. Before Sprint 1 the system could tell who you were; after Sprint 1 it could also decide what your role allowed, prove that decision on the server, and record who signed in and out.

Ronald approved the Sprint 1 plan on 2026-11-04. The main build and its key proof — the staff denial on the audit-logs page — were confirmed the same day, with the themed audit-logs page proven for admin on 2026-11-05.

Scope
Sprint 1 covered three linked pieces:

Server role guard — middleware in the Laravel API that enforces the approved access table on every protected route, rather than relying on the frontend to hide links.

Next.js auth shell — the authenticated frontend shell with a /dashboard landing page and an /audit-logs page, with navigation filtered by role.

Audit logging — login, logout, and failed login written to the existing activity_logs table, using its established columns: user account, action, entity type, entity ID, details, IP address, and creation time.

No new business modules were built in this sprint. Customers, plans, and subscriptions were deliberately left for Sprint 2.

Role rules
The access table approved with the Sprint 1 plan, enforced on the server:

Role
Access in Sprint 1

Admin
Full access

Manager
Read-only

Staff
Full access, plus service control

Technician
Assigned work only

Customer
Own record only

The distinction that matters is where the rule lives. Hiding a navigation link only changes what a user sees; the Sprint 1 guard runs on the server, so visiting a page directly by its address is checked the same way as clicking through the sidebar.

What was built

* Role guard in the API — requests to protected routes are checked against the caller's role before any data is returned. A role that is not allowed receives a denial, not an empty version of the data.

* Auth shell in Next.js — an authenticated layout with /dashboard as the landing page and /audit-logs for roles allowed to see it, with the sidebar showing only the items that role may use.

* Themed login page — the login page received the same dark navy and cyan theme and the large transparent Jilltek logo as the rest of the app, but with no sidebar. Login happens before a role exists, so there is no role-filtered navigation to show.

* Themed dashboard — the dashboard was proven in the new theme: transparent Jilltek logo at the top of the sidebar with no dark box behind it, active-item highlighting, a topbar user chip showing the signed-in account and role, and a welcome card confirming the signed-in user flow works end to end.

* Themed /audit-logs page — the audit-logs page was rebuilt in the same themed shell, keeping the Sprint 1 logic and the exact denial message for roles that are not allowed. Two display improvements came with it:

* A Manila-time display fix, applied in the frontend only. Times are still stored in Coordinated Universal Time (UTC) in the database; for example, 2026-11-04 17:38:36 UTC displays as 2026-11-05 01:38:36 in Manila time.

An entity column, showing what each audit row refers to. Sign-in and sign-out rows correctly show the user account as their entity.

What was proven

The server guard, not just the hidden link
The decisive Sprint 1 check was a direct visit, not a click through navigation:
A non-admin, non-manager account visiting /audit-logs directly saw "Access denied for your role." That proves the server role guard rejects the request itself — a missing sidebar link alone would not stop a direct visit.

Navigation and roles

Role-filtered navigation was proven for three of the five roles during Sprint 1, through their own dashboards and sidebars.
The themed /audit-logs page was proven for admin on 2026-11-05: the sidebar showed Audit Logs as the active item and the audit table rendered inside its card, with Manila times and the entity column in place.

Known gaps and notes

Two dashboards were unshown at Sprint 1 close. The admin and technician dashboards had not yet been screenshot-proven when Sprint 1 was called effectively complete. Their navigation mapping was already proven by the other three roles, so this was a proof gap, not a known defect. Both dashboards were later proven during Sprint 2 work, when each role was shown landing on its own dashboard.

The themed audit-logs denial came later. In Sprint 1 the staff denial was proven on the plain page. The same denial on the themed /audit-logs page was only proven during Sprint 2 close-out, when staff visiting it directly again saw "Access denied for your role." inside the themed card, with no audit rows.

Hardening was deliberately deferred. Two-factor authentication and storing the session token in an httpOnly cookie instead of browser storage were both left out of Sprint 1 on purpose. They are scheduled for the Sprint 9 hardening work, not forgotten.

What Sprint 1 did not do

No customers, plans, or subscriptions — that is Sprint 2, which reused these same role rules and added audit logging on create and edit.

No billing or payments — that is Sprint 3.

No two-factor authentication and no httpOnly-cookie token storage — deferred to Sprint 9 hardening, as noted above.

Bottom line

Sprint 1 gave Jilltek its security foundation: logins that are audited, a role guard that holds up on a direct visit and not just in the navigation, and an auth shell in the app's dark navy and cyan theme. Sprint 2 built directly on it, applying the same access table to customers, plans, and subscriptions.