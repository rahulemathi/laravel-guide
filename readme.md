# Laravel Beginner Starter Guide

This repository contains a collection of simple examples that walk you through the most common tasks you’ll perform when you start building a Laravel application.  
It is aimed at people who have never used Laravel before, so every section explains the *why* and the *how* in plain language and includes fully‑commented code snippets.

---

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Routing](#routing)
- [Controllers](#controllers)
- [Migrations](#migrations)
- [Seeders & Factories](#seeders--factories)
- [Eloquent Models](#eloquent-models)
- [Query Builder](#query-builder)
- [Soft Deletes & Timestamps](#soft-deletes--timestamps)
- [Jobs & Queues](#jobs--queues)
- [Events & Listeners](#events--listeners)
- [Notifications](#notifications)
- [Mailing](#mailing)
- [Authentication](#authentication)
- [Authorization](#authorization)
- [Middleware](#middleware)
- [CSRF Protection](#csrf-protection)
- [Contributing](#contributing)

---

## Introduction

Laravel is a popular PHP framework that makes building web applications fast, clean, and fun.  
This guide shows you how to:

* Define routes that connect URLs to code.
* Write controllers that contain the logic for a request.
* Create database tables with migrations.
* Seed data and generate fake data with factories.
* Work with the database using Eloquent ORM or the Query Builder.
* Handle soft deletes, timestamps, jobs, queues, events, notifications, mailing, authentication, authorization, middleware, and CSRF protection—all the building blocks for a modern web app.

---

## Installation

> **Prerequisites** – PHP ≥ 8.1, Composer, and a database server (MySQL, PostgreSQL, SQLite, etc.)

1. **Create a new Laravel project**

   ```bash
   composer create-project --prefer-dist laravel/laravel beginner-app
   ```

2. **Navigate into the project**

   ```bash
   cd beginner-app
   ```

3. **Set up the database**

   Edit the `.env` file to match your database credentials:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=beginner_app
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. **Run migrations**

   ```bash
   php artisan migrate
   ```

5. **Start the development server**

   ```bash
   php artisan serve
   ```

   Open `http://127.0.0.1:8000` in your browser.

---

## Routing

Routing tells Laravel which code to run when a user visits a URL.

```php
// routes/web.php

use Illuminate\Support\Facades\Route;

// Simple route that returns a string
Route::get('/hello', function () {
    return 'Hello, Laravel!';
});

// Route with a variable part
Route::get('/user/{id}', function ($id) {
    return "User ID: {$id}";
});
```

- `Route::get` handles HTTP GET requests.  
- The URL path is the first argument.  
- The second argument can be a closure (anonymous function) or a controller method.

**Tip:** Keep routes in `routes/web.php` for web pages and `routes/api.php` for API endpoints.

---

## Controllers

Controllers organize the logic for a route. They keep your routes clean.

```bash
# Create a controller named UserController
php artisan make:controller UserController
```

```php
// app/Http/Controllers/UserController.php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\Request;

class UserController extends Controller
{
    // Show a list of users
    public function index()
    {
        $users = User::all();          // Fetch all users
        return view('users.index', compact('users'));
    }

    // Show a single user
    public function show($id)
    {
        $user = User::findOrFail($id); // Fetch user or 404
        return view('users.show', compact('user'));
    }
}
```

Add the routes:

```php
// routes/web.php

use App\Http\Controllers\UserController;

Route::get('/users', [UserController::class, 'index']);
Route::get('/users/{id}', [UserController::class, 'show']);
```

**Views** (`resources/views/users/index.blade.php` etc.) can use Blade syntax to display data.

---

## Migrations

Migrations are like version control for your database schema.

```bash
# Create a migration to make a 'posts' table
php artisan make:migration create_posts_table
```

```php
// database/migrations/2025_10_01_000000_create_posts_table.php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreatePostsTable extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();               // Primary key (auto‑increment)
            $table->string('title');    // Title of the post
            $table->text('body');       // Content
            $table->timestamps();       // created_at & updated_at
        });
    }

    public function down()
    {
        Schema::dropIfExists('posts');
    }
}
```

Run the migration:

```bash
php artisan migrate
```

If you need to roll back:

```bash
php artisan migrate:rollback
```

---

## Seeders & Factories

Seeders insert real data into your tables. Factories generate fake data for testing.

1. **Create a factory**

   ```bash
   php artisan make:factory PostFactory --model=Post
   ```

   ```php
   // database/factories/PostFactory.php

   namespace Database\Factories;

   use App\Models\Post;
   use Illuminate\Database\Eloquent\Factories\Factory;

   class PostFactory extends Factory
   {
       protected $model = Post::class;

       public function definition()
       {
           return [
               'title' => $this->faker->sentence,
               'body'  => $this->faker->paragraph,
           ];
       }
   }
   ```

2. **Create a seeder**

   ```bash
   php artisan make:seeder PostsTableSeeder
   ```

   ```php
   // database/seeders/PostsTableSeeder.php

   namespace Database\Seeders;

   use App\Models\Post;
   use Illuminate\Database\Seeder;

   class PostsTableSeeder extends Seeder
   {
       public function run()
       {
           // Create 10 fake posts
           Post::factory()->count(10)->create();
       }
   }
   ```

3. **Run the seeder**

   ```bash
   php artisan db:seed --class=PostsTableSeeder
   ```

---

## Eloquent Models

Eloquent is Laravel’s “active record” ORM. A model represents a single database table.

```php
// app/Models/Post.php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    // The table name is inferred from the class name.
    // If you need a different table name, set the protected $table property.

    // Columns that can be mass‑assigned
    protected $fillable = ['title', 'body'];
}
```

**Basic operations**

```php
// Create
$post = Post::create(['title' => 'Hello', 'body' => 'World']);

// Read
$first = Post::first();                     // First record
$byId  = Post::find(5);                     // By primary key
$bySlug = Post::where('slug', 'welcome')->first(); // Custom query

// Update
$post->title = 'Updated';
$post->save();

// Delete
$post->delete();      // Hard delete
```

---

## Query Builder

If you need to write custom SQL or prefer a lightweight approach, use the Query Builder.

```php
use Illuminate\Support\Facades\DB;

// Simple SELECT
$users = DB::table('users')->where('active', 1)->get();

// INSERT
DB::table('users')->insert([
    'name' => 'John',
    'email' => 'john@example.com',
    'password' => bcrypt('secret')
]);

// UPDATE
DB::table('users')
    ->where('id', 1)
    ->update(['name' => 'Jane']);

// DELETE
DB::table('users')->where('id', 1)->delete();
```

**Tip:** Eloquent is built on top of the Query Builder, so you can mix both as needed.

---

## Soft Deletes & Timestamps

1. **Soft deletes** – Mark a row as deleted instead of removing it.

   ```php
   // Add the trait to the model
   use Illuminate\Database\Eloquent\SoftDeletes;

   class Post extends Model
   {
       use SoftDeletes;          // Enables soft deletes

       protected $dates = ['deleted_at']; // Optional in newer Laravel
   }
   ```

   Update the migration:

   ```php
   $table->softDeletes(); // Adds a deleted_at column
   ```

   Delete a row softly:

   ```php
   $post->delete();              // Sets deleted_at
   ```

   Restore a deleted row:

   ```php
   $post->restore();
   ```

2. **Timestamps** – `created_at` and `updated_at` are added automatically with `$table->timestamps();`.  
   They are maintained by Eloquent when you create or update a model.

---

## Jobs & Queues

Jobs are small units of work that can be processed later, e.g., sending emails or resizing images.

```bash
# Create a job
php artisan make:job SendWelcomeEmail
```

```php
// app/Jobs/SendWelcomeEmail.php

namespace App\Jobs;

use App\Mail\WelcomeMail;
use App\Models\User;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Mail;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class SendWelcomeEmail implements ShouldQueue
{
    use InteractsWithQueue, Queueable, SerializesModels;

    protected $user;

    public function __construct(User $user)
    {
        $this->user = $user;
    }

    public function handle()
    {
        Mail::to($this->user->email)->send(new WelcomeMail($this->user));
    }
}
```

Dispatch the job:

```php
SendWelcomeEmail::dispatch($user);
```

**Queue drivers** – By default, Laravel uses the `sync` driver (runs immediately). For real queues, configure a driver in `.env` (`QUEUE_CONNECTION=database`, `redis`, etc.) and run `php artisan queue:work`.

---

## Events & Listeners

Events let you separate a piece of code that occurs from the code that responds to it.

```bash
# Create an event
php artisan make:event UserRegistered
```

```php
// app/Events/UserRegistered.php

namespace App\Events;

use App\Models\User;
use Illuminate\Queue\SerializesModels;

class UserRegistered
{
    use SerializesModels;

    public $user;

    public function __construct(User $user)
    {
        $this->user = $user;
    }
}
```

Create a listener:

```bash
php artisan make:listener SendWelcomeEmailListener --event=UserRegistered
```

```php
// app/Listeners/SendWelcomeEmailListener.php

namespace App\Listeners;

use App\Events\UserRegistered;

class SendWelcomeEmailListener
{
    public function handle(UserRegistered $event)
    {
        // Send an email to the newly registered user
        // (You can dispatch a Job here if you prefer)
    }
}
```

Register them in `EventServiceProvider`:

```php
// app/Providers/EventServiceProvider.php

protected $listen = [
    'App\Events\UserRegistered' => [
        'App\Listeners\SendWelcomeEmailListener',
    ],
];
```

Trigger the event:

```php
event(new UserRegistered($user));
```

---

## Notifications

Notifications are a unified way to send messages via mail, database, Slack, etc.

```bash
# Create a notification
php artisan make:notification PasswordReset
```

```php
// app/Notifications/PasswordReset.php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;

class PasswordReset extends Notification
{
    use Queueable;

    protected $token;

    public function __construct($token)
    {
        $this->token = $token;
    }

    public function via($notifiable)
    {
        return ['mail']; // Only send via email
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('Reset Your Password')
            ->greeting('Hello!')
            ->line('You requested a password reset.')
            ->action('Reset Password', url(route('password.reset', $this->token, false)))
            ->line('If you didn’t request this, no further action is needed.');
    }
}
```

Send the notification:

```php
$user->notify(new \App\Notifications\PasswordReset($token));
```

---

## Mailing

Laravel makes sending emails easy.

```bash
# Create a mailable
php artisan make:mail WelcomeMail
```

```php
// app/Mail/WelcomeMail.php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class WelcomeMail extends Mailable
{
    use Queueable, SerializesModels;

    public $user; // Public so Blade can access it

    public function __construct($user)
    {
        $this->user = $user;
    }

    public function build()
    {
        return $this->subject('Welcome to Our App')
                    ->view('emails.welcome'); // resources/views/emails/welcome.blade.php
    }
}
```

Send it:

```php
Mail::to($user->email)->send(new \App\Mail\WelcomeMail($user));
```

Make sure your mail settings in `.env` are correct (SMTP host, port, username, password).

---

## Authentication

Laravel provides a full authentication scaffold with `laravel/ui` or `jetstream`.

```bash
# Install UI scaffolding
composer require laravel/ui
php artisan ui bootstrap --auth
npm install && npm run dev
```

This adds:

- Login, register, forgot password, email verification pages.
- Routes in `routes/web.php` like `/login`, `/register`.
- Controllers and views under `app/Http/Controllers/Auth` and `resources/views/auth`.

To protect routes, use the `auth` middleware:

```php
Route::get('/dashboard', function () {
    return view('dashboard');
})->middleware('auth');
```

Now only logged‑in users can access `/dashboard`.

---

## Authorization

Authorization decides *what* a logged‑in user is allowed to do.

### Gates (simple)

```php
// app/Providers/AuthServiceProvider.php

use Illuminate\Support\Facades\Gate;

public function boot()
{
    Gate::define('view-dashboard', function ($user) {
        return $user->role === 'admin';
    });
}
```

Use it in a controller:

```php
if (Gate::allows('view-dashboard')) {
    // Show admin dashboard
}
```

### Policies (more complex)

```bash
# Create a policy
php artisan make:policy PostPolicy --model=Post
```

```php
// app/Policies/PostPolicy.php

namespace App\Policies;

use App\Models\User;
use App\Models\Post;

class PostPolicy
{
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id;
    }
}
```

Register the policy:

```php
// app/Providers/AuthServiceProvider.php

protected $policies = [
    Post::class => PostPolicy::class,
];
```

Then in a controller:

```php
$this->authorize('update', $post);
```

If the user is not allowed, a 403 error is thrown automatically.

---

## Middleware

Middleware sits between a request and a response. It can check auth, log, modify headers, etc.

```bash
# Create a middleware
php artisan make:middleware CheckRole
```

```php
// app/Http/Middleware/CheckRole.php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class CheckRole
{
    public function handle(Request $request, Closure $next, $role)
    {
        if (!Auth::check() || Auth::user()->role !== $role) {
            abort(403); // Forbidden
        }

        return $next($request);
    }
}
```

Register it in `app/Http/Kernel.php`:

```php
protected $routeMiddleware = [
    'role' => \App\Http\Middleware\CheckRole::class,
];
```

Use it on a route:

```php
Route::get('/admin', function () {
    // ...
})->middleware('role:admin');
```

---

## Final Thoughts

These building blocks—Eloquent, Query Builder, Auth, Jobs, Events, Notifications, Mailing, Middleware, and Policies—let you build a full, clean, and maintainable Laravel application.  

Start small, mix and match features, and always test your code.

Happy coding! 🚀

--- 

**Next Steps**

- Explore the `php artisan` command list to discover more helpers.
- Write tests (`php artisan make:test`) to ensure your code behaves as expected.
- Read the official Laravel docs for deeper dives into each topic.