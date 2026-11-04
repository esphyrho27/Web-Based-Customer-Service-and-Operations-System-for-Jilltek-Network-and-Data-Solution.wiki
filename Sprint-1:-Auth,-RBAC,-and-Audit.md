Laravel is in C:\xampp\htdocs\jilltek, Next.js in C:\xampp\htdocs\jilltek-web. Keep both servers running; PHP files reload per request, so no serve restart is needed unless the middleware alias doesn't pick up.

Step 1 — Role middleware
Create app\Http\Middleware\CheckRole.php:

php


<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class CheckRole
{
    public function handle(Request $request, Closure $next, ...$roles): Response
    {
        $user = $request->user();

        if (! $user) {
            abort(401, 'Unauthenticated.');
        }

        // Admin has full access, per the approved access table.
        if ($user->role === 'admin') {
            return $next($request);
        }

        if (! in_array($user->role, $roles, true)) {
            abort(403, 'Forbidden: this role cannot access this resource.');
        }

        return $next($request);
    }
}
Register it in bootstrap/app.php: add this import at the top:

php


use App\Http\Middleware\CheckRole;
And inside the withMiddleware closure, add:

php


$middleware->alias([
    'role' => CheckRole::class,
]);
Note: this checks the role only. Customer-own-data (a customer must not read another customer's record) still needs an ownership check inside the controller — that comes with the real customer endpoints in Sprint 2, not with this middleware alone.

Step 2 — Audit logger
Create app\Services\AuditLogger.php:

php


<?php

namespace App\Services;

use Illuminate\Support\Facades\DB;

class AuditLogger
{
    public static function log(
        ?int $userId,
        string $action,
        ?string $entityType = null,
        ?int $entityId = null,
        ?string $details = null,
        ?string $ip = null,
    ): void {
        DB::table('activity_logs')->insert([
            'user_account_id' => $userId,
            'action' => $action,
            'entity_type' => $entityType,
            'entity_id' => $entityId,
            'details' => $details,
            'ip_address' => $ip,
            'created_at' => now(),
        ]);
    }
}
Those columns match your v5 activity_logs table exactly: user_account_id, action, entity_type, entity_id, details, ip_address, created_at.

Step 3 — Log auth events in AuthController
In app\Http\Controllers\Api\AuthController.php, add at the top:

php


use App\Services\AuditLogger;
Then, in the login method:

On success, just before returning the user + token, add:
php


AuditLogger::log($user->id, 'LOGIN', 'user_account', $user->id, 'User logged in', $request->ip());
On failure (the 401 branch), just before returning the 401, add:
php


if ($user) {
    AuditLogger::log($user->id, 'LOGIN_FAILED', 'user_account', $user->id, 'Failed login attempt', $request->ip());
} else {
    AuditLogger::log(null, 'LOGIN_FAILED', 'user_account', null, 'Failed login attempt for unknown login: ' . $data['login'], $request->ip());
}
(If your failure branch doesn't have a $user variable in scope, use the first line only when the user was found, and the null version otherwise — never log a password, only the attempted username.)

In the logout method, before deleting the current token, add:

php


AuditLogger::log($user->id, 'LOGOUT', 'user_account', $user->id, 'User logged out', $request->ip());
Use whatever variable your logout method already uses for the authenticated user.

Step 4 — Audit controller
Create app\Http\Controllers\Api\AuditLogController.php:

php


<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class AuditLogController extends Controller
{
    public function index(Request $request)
    {
        $logs = DB::table('activity_logs')
            ->leftJoin('user_accounts', 'activity_logs.user_account_id', '=', 'user_accounts.id')
            ->select('activity_logs.*', 'user_accounts.username')
            ->orderByDesc('activity_logs.created_at')
            ->orderByDesc('activity_logs.id')
            ->limit(100)
            ->get();

        return response()->json(['data' => $logs]);
    }
}
Step 5 — Routes (replace the whole routes/api.php)
This keeps your Sprint 0 routes and adds the audit route plus two Sprint 1 probe endpoints. The probes exist only to prove RBAC — real module routes will replace them in Sprints 2–3, so don't treat them as features.

php


<?php

use App\Http\Controllers\Api\AuditLogController;
use App\Http\Controllers\Api\AuthController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');

Route::post('/login', [AuthController::class, 'login']);

Route::middleware('auth:sanctum')->group(function () {
    Route::get('/me', [AuthController::class, 'me']);
    Route::post('/logout', [AuthController::class, 'logout']);

    Route::get('/audit-logs', [AuditLogController::class, 'index'])
        ->middleware('role:admin,manager');

    // Sprint 1 RBAC probes (to be replaced by real module routes).
    Route::get('/rbac-read', function (Request $request) {
        return response()->json(['ok' => true, 'role' => $request->user()->role]);
    })->middleware('role:admin,manager');

    Route::post('/rbac-write', function (Request $request) {
        return response()->json(['ok' => true, 'role' => $request->user()->role]);
    })->middleware('role:admin,staff');
});
Check syntax, in C:\xampp\htdocs\jilltek:



php -l app\Http\Middleware\CheckRole.php
php -l app\Services\AuditLogger.php
php -l app\Http\Controllers\Api\AuditLogController.php
php -l app\Http\Controllers\Api\AuthController.php
php -l routes\api.php
php -l bootstrap\app.php
All six must say "No syntax errors". If the middleware alias doesn't take effect, restart php artisan serve once — that's the only restart in Sprint 1.

Step 6 — Prove RBAC with PowerShell (before Next.js)
Get a token for each role, exactly as in Sprint 0 (assign each response to a variable, e.g. $admin, $manager, $staff, $jorge), then run these. Add -Headers @{ Accept = 'application/json' } so a 403 comes back as JSON, not an HTML page. A 403 here is a passing result for the denied role — PowerShell will show it as an error, that's expected.



# Read probe: admin and manager should get 200, staff and customer should get 403
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-read -Headers @{ Authorization = "Bearer $($admin.token)"; Accept = 'application/json' }
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-read -Headers @{ Authorization = "Bearer $($manager.token)"; Accept = 'application/json' }
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-read -Headers @{ Authorization = "Bearer $($staff.token)"; Accept = 'application/json' }
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-read -Headers @{ Authorization = "Bearer $($jorge.token)"; Accept = 'application/json' }

# Write probe: admin and staff should get 200, manager and customer should get 403
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-write -Method Post -Headers @{ Authorization = "Bearer $($admin.token)"; Accept = 'application/json' }
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-write -Method Post -Headers @{ Authorization = "Bearer $($manager.token)"; Accept = 'application/json' }
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/rbac-write -Method Post -Headers @{ Authorization = "Bearer $($staff.token)"; Accept = 'application/json' }

# Audit log: admin and manager 200, staff 403
Invoke-RestMethod -Uri http://127.0.0.1:8000/api/audit-logs -Headers @{ Authorization = "Bearer $($admin.token)"; Accept = 'application/json' }
Also confirm in phpMyAdmin that auth events are being written:

sql


SELECT a.action, u.username, a.details, a.created_at
FROM activity_logs a
LEFT JOIN user_accounts u ON a.user_account_id = u.id
ORDER BY a.created_at DESC, a.id DESC
LIMIT 20;
You should see LOGIN, LOGIN_FAILED (from any wrong-password attempt), and LOGOUT rows.

Step 7 — Next.js: API helper
Create app\lib\api.ts in jilltek-web:

ts


export const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function apiFetch(path: string, token: string | null, options: RequestInit = {}) {
  const headers: Record<string, string> = {
    'Content-Type': 'application/json',
    Accept: 'application/json',
    ...((options.headers as Record<string, string>) || {}),
  };
  if (token) {
    headers.Authorization = `Bearer ${token}`;
  }
  return fetch(`${API_URL}${path}`, { ...options, headers });
}

export async function fetchMe(token: string) {
  const res = await apiFetch('/api/me', token);
  if (!res.ok) {
    return null;
  }
  return res.json();
}
Step 8 — Next.js: protected dashboard
Create app\dashboard\page.tsx:

tsx


'use client';

import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import { apiFetch, fetchMe } from '../lib/api';

type JilltekUser = {
  id: number;
  username: string;
  email: string;
  role: string;
};

const NAV: Record<string, string[]> = {
  admin: ['Customers', 'Plans', 'Billing', 'Tickets', 'Technicians', 'Reports', 'Audit Logs'],
  manager: ['Reports', 'Audit Logs'],
  staff: ['Customers', 'Plans', 'Billing', 'Tickets', 'Scheduling'],
  technician: ['My Jobs', 'My Tickets'],
  customer: ['My Account', 'My Bills', 'My Tickets'],
};

export default function DashboardPage() {
  const router = useRouter();
  const [user, setUser] = useState<JilltekUser | null>(null);
  const [checking, setChecking] = useState(true);

  useEffect(() => {
    const token = localStorage.getItem('jilltek_token');
    if (!token) {
      router.push('/login');
      return;
    }
    fetchMe(token).then((me) => {
      if (!me) {
        localStorage.removeItem('jilltek_token');
        router.push('/login');
        return;
      }
      setUser(me);
      setChecking(false);
    });
  }, [router]);

  async function handleLogout() {
    const token = localStorage.getItem('jilltek_token');
    if (token) {
      await apiFetch('/api/logout', token, { method: 'POST' });
    }
    localStorage.removeItem('jilltek_token');
    router.push('/login');
  }

  if (checking || !user) {
    return <main style={{ maxWidth: 480, margin: '80px auto', fontFamily: 'sans-serif' }}>Checking login…</main>;
  }

  const items = NAV[user.role] || [];

  return (
    <main style={{ maxWidth: 720, margin: '80px auto', fontFamily: 'sans-serif' }}>
      <h1>Jilltek Dashboard</h1>
      <p>Logged in as {user.username} — role: {user.role}</p>
      <ul>
        {items.map((item) =>
          item === 'Audit Logs' ? (
            <li key={item}><a href="/audit-logs">{item}</a></li>
          ) : (
            <li key={item}>{item} (coming in a later sprint)</li>
          ),
        )}
      </ul>
      <button onClick={handleLogout}>Log out</button>
    </main>
  );
}
The nav items other than Audit Logs are placeholders on purpose — they become real pages in Sprints 2–4. The point of this page is the guard: no token or an invalid token bounces you to /login, and the nav is filtered by the role from /me, not by anything the browser claims.

Step 9 — Next.js: audit-logs page
Create app\audit-logs\page.tsx:

tsx


'use client';

import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';
import { apiFetch, fetchMe } from '../lib/api';

type AuditRow = {
  id: number;
  username: string | null;
  action: string;
  entity_type: string | null;
  details: string | null;
  created_at: string | null;
};

export default function AuditLogsPage() {
  const router = useRouter();
  const [logs, setLogs] = useState<AuditRow[]>([]);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const token = localStorage.getItem('jilltek_token');
    if (!token) {
      router.push('/login');
      return;
    }
    fetchMe(token).then(async (me) => {
      if (!me) {
        localStorage.removeItem('jilltek_token');
        router.push('/login');
        return;
      }
      const res = await apiFetch('/api/audit-logs', token);
      if (res.status === 403) {
        setError('Access denied for your role.');
        setLoading(false);
        return;
      }
      if (!res.ok) {
        setError('Could not load audit logs.');
        setLoading(false);
        return;
      }
      const data = await res.json();
      setLogs(data.data || []);
      setLoading(false);
    });
  }, [router]);

  if (loading) {
    return <main style={{ maxWidth: 900, margin: '80px auto', fontFamily: 'sans-serif' }}>Loading…</main>;
  }

  return (
    <main style={{ maxWidth: 900, margin: '40px auto', fontFamily: 'sans-serif' }}>
      <h1>Audit Logs</h1>
      <p><a href="/dashboard">Back to dashboard</a></p>
      {error && <p style={{ color: 'red' }}>{error}</p>}
      {!error && (
        <table>
          <thead>
            <tr>
              <th style={{ textAlign: 'left' }}>When</th>
              <th style={{ textAlign: 'left' }}>User</th>
              <th style={{ textAlign: 'left' }}>Action</th>
              <th style={{ textAlign: 'left' }}>Details</th>
            </tr>
          </thead>
          <tbody>
            {logs.map((row) => (
              <tr key={row.id}>
                <td>{row.created_at}</td>
                <td>{row.username || '(unknown)'}</td>
                <td>{row.action}</td>
                <td>{row.details}</td>
              </tr>
            ))}
          </tbody>
        </table>
      )}
    </main>
  );
}
Step 10 — Login redirects to the dashboard
In app\login\page.tsx, add at the top:

tsx


import { useRouter } from 'next/navigation';
Add inside the component, next to the other useState lines:

tsx


const router = useRouter();
And in handleSubmit, right after setUser(data.user);, add:

tsx


router.push('/dashboard');
From now on, a successful login lands on /dashboard instead of staying on the login page's "Logged in" view.

Sprint 1 close-out checks
PowerShell probe matrix from Step 6 matches exactly: read = admin/manager only, write = admin/staff only, audit = admin/manager only.
Browser: log in as manager → /dashboard shows Reports + Audit Logs only, /audit-logs loads. Log out, log in as staff1 → /dashboard shows staff nav, /audit-logs shows "Access denied for your role." Log in as jorge.soriano → /dashboard shows customer nav only.
phpMyAdmin audit query shows LOGIN, LOGOUT, and any LOGIN_FAILED rows.
Visiting /dashboard with no token (log out first, or a private window) bounces to /login.