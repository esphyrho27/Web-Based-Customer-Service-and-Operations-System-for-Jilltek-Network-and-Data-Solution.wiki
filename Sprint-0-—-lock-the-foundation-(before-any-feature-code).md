**Sprint 0** — lock the foundation (before any feature code)

**Step 0** — Database first
Start Apache and MySQL in the XAMPP Control Panel. In phpMyAdmin, import jilltek_db.sql, then jilltek_db_seed_500.sql. Verify with these queries: 31 tables, 10 views, 13 users before the seed and 513 after it. If this isn't done, every Laravel step after it will fail with a table-not-found error, so don't skip it.

**Step 1** — Check your PHP version
Open PowerShell or the XAMPP Shell and run:

C:\xampp\php\php.exe -v
Send me that version when you have it, because it decides the Laravel version:

PHP 8.2 or higher: composer create-project laravel/laravel jilltek
PHP 8.1: composer create-project laravel/laravel:^10.0 jilltek
PHP 8.0 or lower: update XAMPP first, don't force an old Laravel.

**Step 2** — Install Composer beside XAMPP PHP
Download Composer-Setup.exe from getcomposer.org and run it. When it asks you to choose php.exe, browse to C:\xampp\php\php.exe — do not let it pick a different PHP on your system. Close and reopen your terminal, then run:

composer --version
C:\xampp\php\php.exe -m
php -m must list pdo_mysql. If it doesn't, open C:\xampp\php\php.ini, uncomment these lines (remove the ; at the start), save, and check again: pdo_mysql, mbstring, openssl, tokenizer, xml, ctype, json, bcmath, fileinfo, curl.

**Step 3** — Create the Laravel project
From C:\xampp\htdocs, run the create-project command from Step 1, then:



cd jilltek
Do not open http://localhost/jilltek in a browser — that serves the project root, not the public folder. In Sprint 0 you will use php artisan serve instead, which serves the right folder.

**Step 4** — Point Laravel at jilltek_db
Edit the .env file in the project root:

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=jilltek_db
DB_USERNAME=root
DB_PASSWORD=
Leave DB_PASSWORD empty if your XAMPP MySQL root has no password, which is the XAMPP default. If you set a root password before, put that there instead.

Test the connection without migrating anything yet:



php artisan db:show
That should list the jilltek_db tables. If it errors, fix the .env or the import from Step 0 before going further.

**Step 5** — Do NOT run the default migrations
This is the trap in Sprint 0. Laravel's default migration creates a users table, but your system uses user_accounts, not users. Do not run php artisan migrate yet, and definitely never run migrate:fresh — that would wipe the database you just imported. Before any future migrate, delete database/migrations/0001_01_01_000000_create_users_table.php. The jobs and cache migrations can stay for later, when the queue is needed.

Step 6 — Point the User model at user_accounts
Your table is different from Laravel's default in two ways that matter: the table is called user_accounts, and the password column is called password_hash, not password. The seed hashes are bcrypt ($2y$...), which Laravel understands, so no password conversion is needed. Replace app/Models/User.php with:



<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    protected $table = 'user_accounts';

    protected $fillable = ['username', 'email', 'password_hash', 'role', 'is_active'];

    protected $hidden = ['password_hash'];

    protected $casts = ['is_active' => 'boolean'];

    public function getAuthPassword()
    {
        return $this->password_hash;
    }
}
The getAuthPassword method is the key part — without it, Laravel looks for a password column that doesn't exist and every login fails. Check that config/auth.php still points its user provider at App\Models\User, which is the Laravel default, so no change is needed there.

**Step 7** — A minimal login, no starter kit
Don't install Breeze or Jetstream for Sprint 0 — both expect the default users table and will fight your schema. Build one small controller instead, app/Http/Controllers/AuthController.php:



<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;

class AuthController extends Controller
{
    public function showLogin()
    {
        return view('auth.login');
    }

    public function login(Request $request)
    {
        $request->validate([
            'login' => 'required|string',
            'password' => 'required|string',
        ]);

        $user = User::where('username', $request->login)
            ->orWhere('email', $request->login)
            ->first();

        if (! $user || ! $user->is_active || ! Hash::check($request->password, $user->password_hash)) {
            return back()->withErrors(['login' => 'These credentials do not match our records.']);
        }

        Auth::login($user);
        $request->session()->regenerate();

        return redirect()->intended('/dashboard');
    }

    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect('/login');
    }
}
This accepts either a username or an email, and it enforces is_active, which Auth::attempt alone would not do unless you add it as a condition. In routes/web.php:



use App\Http\Controllers\AuthController;

Route::redirect('/', '/login');
Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login']);
Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth');
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('auth');
And a plain login view at resources/views/auth/login.blade.php with a form posting to /login, an input named login, an input named password, and @csrf inside the form. For Sprint 0, the dashboard view only needs to show the logged-in user's username, email, and role, plus a logout button. Proper role dashboards are Sprint 1.

**Step 8** — Run it and prove the seed logins work


php artisan serve
Open http://127.0.0.1:8000/login and test, all with the sample password password123 (sample only, change before any real use):

admin, or admin@jilltek.local, should land on the dashboard showing role admin
manager / manager@jilltek.local should show role manager
staff1 and tech1 should show their roles
alberto.reyes / alberto.reyes@example.com should show role customer — this is seed customer 1001, and it proves the seed accounts log in, not just the staff accounts
A wrong password should stay on the login page with an error
If something breaks, check in this order: MySQL not started in XAMPP, wrong DB_PASSWORD, wrong DB_DATABASE, pdo_mysql missing from php -m, Composer using the wrong php.exe, or a missing getAuthPassword method. If you ever ran migrate:fresh by accident, re-import the schema and seed files from Step 0 — that's the recovery.

