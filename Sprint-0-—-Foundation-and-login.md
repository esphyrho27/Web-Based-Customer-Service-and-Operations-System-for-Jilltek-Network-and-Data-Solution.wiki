It laid the foundation for the Jilltek system: a Laravel project created beside the existing XAMPP setup, connected to the existing v5 database, with a working login built on the accounts table that was already in that database. No business features were built in this sprint — its job was to prove the stack works end to end, so Sprint 1 and later sprints could build features instead of fighting setup.
Sprint 0 followed the approval of the 11-module Jilltek plan on 2026-11-04. The Laravel project and the login fix were both confirmed on 2026-11-04.

**The database it started from**
Sprint 0 did not design a new database. It started from the v5 database that had already landed:

* 31 tables and 10 views, with 62 foreign keys.
* Reference areas are the five Camiguin municipalities — Mambajao, Catarman, Sagay, Mahinog, and Guinsiliban — replacing the earlier Cagayan de Oro sample areas.
* A 500-customer demo seed. The seed is demo data only and is never to be loaded over live data.
* The v5 file was tested clean on a scratch MariaDB instance before use, and the earlier v4 version was kept for reference, along with a v4-to-v5 migration.

Ronald's actual XAMPP copy was verified separately from a phpMyAdmin export, and it is not identical to a fresh v5 import. His copy is a migrated v4-to-v5 database with the seed applied, running on MariaDB 10.11.16 with PHP 8.5.12, so some counts differ from the fresh file. Those differences are recorded under Known gaps and notes below, because they affect which test accounts work.

**What was built**

* Laravel project — created on Ronald's PC in the XAMPP web folder, running Laravel 13.40.0 on PHP 8.5.12. Composer was set up beside the XAMPP PHP installation to create it.
* Database connection — the project's environment was set to MySQL and the jilltek_db database. With the intl extension enabled, the database inspection command completed and reported the database at 5.39 MB.
* User model adapted to the existing schema — instead of Laravel's default users table, the User model uses the existing user_accounts table and its password_hash column for authentication.
* Sanctum installed — Laravel Sanctum was added for API token authentication, which the Next.js frontend would use from Sprint 1 onward.
* Minimal login — an authentication controller was created for login against the existing accounts, and it parses cleanly. The plain migration run that was done created only Laravel's supporting tables — cache, jobs, and personal access tokens — and did not touch the Jilltek tables.

**Guardrails that protected the data**

Three rules were set for Sprint 0 and carried into every later sprint:
* No Breeze or Jetstream. Those starter kits assume Laravel's default user setup, which does not match this database. The login was built minimally on the existing user_accounts table instead.
* No default Laravel user migrations. The default users table migration does not match the imported schema, so it was not run against jilltek_db.
* Never run migrate:fresh. A fresh migration would wipe the imported database, including the 500-customer seed and all the v5 tables. This remains a standing rule for the project.

**What was proven**

* The Laravel project connected to the real jilltek_db database, not a placeholder — the database inspection completed against it.
* Login worked with the seed accounts held in user_accounts.
* The customer login was fixed and confirmed. The account jorge.soriano at first failed to log in; after an update that corrected a truncated password hash, Ronald confirmed on 2026-11-04 that the login works. With that confirmation, Sprint 0 was fully closed.

That account is the reliable customer-login test: jorge.soriano is user account 1006, linked to customer 6, so both the login and the customer-profile lookup succeed for it.

**Known gaps and notes**

* Some seed logins have no customer record. Seed logins 1001 to 1005 exist in user_accounts in Ronald's database, but they have no matching customer row, because the seed customers with IDs 1 to 5 were skipped on an ID conflict during his migrated import. Login works for those accounts, but a customer-profile lookup by user account will not find them. Use jorge.soriano for customer-login testing instead.
****Counts in Ronald's copy differ from a fresh v5 import. His database has 510 user accounts rather than 513, and only two technician accounts — tech1 and tech2 — rather than tech1 through tech10. His 500 customers are five older Cagayan de Oro customers plus 495 seeded Camiguin customers with IDs 6 to 500. The older customers had their area cleared by the migration cleanup.
* The phpMyAdmin table count needs reading carefully. His export shows 41 entries because phpMyAdmin counts the 10 views alongside the 31 real tables, and the export first creates stand-in tables for the views before the real view definitions. It is 31 real tables plus 10 views, not 41 real tables.
* The v6 database additions were planned, not built, in Sprint 0. An additive v5-to-v6 plan was approved — Point-to-Point Protocol over Ethernet (PPPoE) fields on subscriptions, customer document uploads, billing tax fields, encrypted device credentials, polling snapshots, Optical Network Unit (ONU) readings, an alerts table, a service-control action log, system settings, and two-factor fields on user accounts. Only parts of it were taken in later sprints, starting with the PPPoE fields in Sprint 2. Nothing was renamed in the plan.

**Decisions recorded during Sprint 0**

* Modules 9 (Network Device Management and Monitoring) and 10 (Service Control) are to be built for both capstone scope and production scope, with a real MikroTik router for the defense demonstration and a mock driver kept only as a fallback.
* Two-factor authentication and hardened token storage were deliberately deferred to the later hardening work in Sprint 9, not built into the foundation sprint.

**What Sprint 0 did not do**
* No server role guard and no audit logging — that is Sprint 1.
* No customers, plans, or subscriptions management — that is Sprint 2.
* No billing, payments, or PayMongo work.
* No Next.js application pages beyond the login target — the frontend auth shell came in Sprint 1.
* No live router integration.

**Bottom line**

Sprint 0 gave Jilltek a proven foundation: a Laravel 13 project on Ronald's XAMPP setup, connected to the real v5 database with its 31 tables and 10 views, and a login that works against the existing user_accounts table — confirmed working for the customer account jorge.soriano after the hash fix. With the guardrails against wiping or mismatching the imported database recorded, Sprint 0 is closed and Sprint 1 (authentication, role guard, and audit logging) could build directly on it.