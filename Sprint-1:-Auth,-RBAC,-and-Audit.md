Laravel auth, the 5 roles, server-side permission checks on every route (not just hidden menu items), the access table exactly as you wrote it, activity logging for billing, device, and account changes, and 2FA for admin and manager. A minimal dashboard here too, just counts from the existing views, so every role has somewhere to land. Full dashboard comes later.

What it builds, in order:

Server-side role guard (Laravel) — a role middleware that checks the token's user role on every protected route, so permissions are enforced by the API, not just by hiding buttons in the browser. It enforces your approved access table:
Admin: full access
Manager: read-only on billing, plus reports and read audit — no service control, no writes
Staff: full customers, plans, billing, tickets, scheduling, plus service control
Technician: assigned jobs/tickets only
Customer: own data only

Next.js auth shell — token survives a page refresh (right now it only lives on the login page), /me is fetched on load, logged-out users are bounced back to /login, and the navigation shows only what that role is allowed to see. The pages themselves stay as role placeholders for now — real module data comes in Sprints 2–3.

Audit logging — every login, logout, and failed login writes a row to activity_logs, and there's a read-only audit view for admin and manager. Later sprints will hook the same log into billing, tickets, and service control writes.
Tests to pass before Sprint 1 closes:
Manager trying a write (e.g. a billing/service-control call) gets 403, while staff gets through
Customer requesting another customer's data gets 403
Technician sees only assigned work
Login/logout events appear in the audit log
What Sprint 1 deliberately does not include: 2FA for admin/manager (that's hardening, Sprint 9), moving the token from localStorage to an httpOnly cookie (also hardening — keeping localStorage for Sprint 1 keeps the test simple), and any customers/billing/ticket screens (Sprints 2–4).

One open point to confirm with your approval: the manager rule above is the new read-only table from the approved plan, which supersedes the earlier "manager = all staff powers" idea. If you actually want manager to keep write powers, say so before I build the guard — changing it later means rewriting the middleware, not just a button.