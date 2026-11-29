# Lab 8 Notes: Laravel MVC Demo

GitHub fork: https://github.com/alexkinger/peer-tutoring-laravel-demo  
Starter: https://github.com/chinmaythorat92/peer-tutoring-laravel-demo

**Codespaces note:** Creating a Codespace from this fork returned HTTP 402 (monthly free Codespaces usage / budget exhausted for `alexkinger`). I completed the walkthrough locally with the same README steps (`composer install`, `.env`, `key:generate`, SQLite migrate, `php artisan serve`). Screenshots below are from that local run. Once Codespaces budget is available, open a Codespace from the fork and use that link for Canvas.

Local run used for evidence: `http://127.0.0.1:8020`

---

## Part 1: Run the Application

Followed the project README inside the Laravel `app` folder:

```bash
cd app
composer install
cp -n .env.example .env
# APP_URL set to the local serve address
php artisan config:clear
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan serve --host=127.0.0.1 --port=8020
```

Walkthrough completed:

1. Opened `/` which redirects to `/requests` (tutoring requests list).
2. Clicked **Request a session** → `/requests/create`.
3. Submitted a valid request (course IS 6465, description 10+ characters, topics, today or future date, preferred time).
4. Landed on `/requests/1` with a success message and saved details.
5. Used **All requests** to return to the list and open the request again.
6. Confirmed validation exists in the controller (topics required, date not in the past, description min 10 characters).

Verified storage with `TutoringRequest::count()` returning `1` after the submit.

---

## Part 2: Explore MVC

### 1. Business purpose

Peer Tutoring Hub lets a student request help for a course. The student picks a course, describes what they need, chooses topics and a preferred date/time, and the app saves that request so it can be reviewed later. This demo focuses on create and read. No login, update, or delete yet.

### 2. One route

In `app/routes/web.php`:

```php
Route::post(
    '/requests',
    [TutoringRequestController::class, 'store']
)->name('requests.store');
```

**What triggers it:** submitting the “Request a session” form (POST from `/requests/create`).

Related routes in the same file:

| Method | URL | Action | User action |
|--------|-----|--------|-------------|
| GET | `/requests` | `index` | Open Tutoring requests / All requests |
| GET | `/requests/create` | `create` | Click Request a session |
| POST | `/requests` | `store` | Submit the form |
| GET | `/requests/{id}` | `show` | Open one request’s details |

`/` redirects to `/requests`.

### 3. Controller

`app/app/Http/Controllers/TutoringRequestController.php`

For the submit workflow, `store()` is responsible for:

- validating course, reason, topics, preferred date, and preferred time
- creating a `TutoringRequest` row when input is valid
- redirecting to the details page with a success flash message
- sending the user back to the form with errors when validation fails

`create()` only prepares the form (allowed courses, topics, times) and returns the Blade view. `index()` and `show()` load data and pick the list or details view.

### 4. Model

`app/app/Models/TutoringRequest.php`

This Eloquent model represents one tutoring request record. Fillable fields: `course`, `reason`, `topics`, `preferred_date`, `preferred_time`. Casts turn `topics` into an array (JSON in SQLite) and `preferred_date` into a date object. The migration also supports a status value (shown in the UI as “Pending review”).

### 5. View / Blade template

`app/resources/views/requests/create.blade.php`

The user sees the request form: course dropdown, preferred date, description textarea, topic checkboxes, preferred time radios, and **Request session**. Validation errors and old input can show here after a failed submit. It extends `layouts/app.blade.php` for shared nav and page chrome.

Other views: `requests/index.blade.php` (list) and `requests/show.blade.php` (one request’s details).

### 6. MVC request flow (submit a tutoring request)

1. **Route:** `POST /requests` → `TutoringRequestController::store` (`requests.store`).
2. **Controller:** `store()` validates the POST body against the allowed course/topic/time lists and the date/description rules.
3. **Model / database:** on success, `TutoringRequest::create([...])` writes a SQLite row (Eloquent). Then the controller redirects to `GET /requests/{id}`.
4. **Route model binding:** Laravel loads that `TutoringRequest` for `show()`.
5. **View:** `requests/show.blade.php` renders the confirmation and session details for the user.

If validation fails, Laravel returns the user to the create form view with errors. No new model row is created.

### 7. Compare to the course project (Lab 7)

| Concern | Laravel demo | Lab 7 Peer Tutoring Hub |
|---------|--------------|-------------------------|
| Routing | `routes/web.php` maps URL + method to a controller action | Separate PHP pages (`request-form.php`, `process-request.php`, etc.) |
| Controller | `TutoringRequestController` coordinates validate → model → redirect/view | Page scripts + `requestService.php` |
| Data access | Eloquent model `TutoringRequest` | `repositories/requestPDO.php` with prepared SQL |
| View | Blade templates under `resources/views` | PHP pages + `includes/header.php`, `nav.php`, `footer.php` |

**Benefit Laravel provides:** clear folders and conventions. Routes, controller, model, and Blade views are easy to find, and validation plus redirects are built in. Less hand-rolled plumbing for a simple CRUD flow.

**Why we are not converting the course project:** the final project is supposed to stay on the Lab 7 layered architecture we already secured (auth, sessions, CSRF, ownership, PDO). Migrating mid-course would burn time on framework setup instead of finishing required features on a stack we already tested.

---

## Part 3: Evidence of Completion

### 1. Running application

Screenshots (local serve after README setup):

- `screenshots/01-requests-list.png` — Tutoring requests list with Request #1
- `screenshots/02-request-form.png` — Request a tutoring session form
- `screenshots/03-request-details.png` — Saved request details for Request #1

### 2. One file from each MVC area

| MVC area | File | Screenshot / description |
|----------|------|--------------------------|
| Route | `app/routes/web.php` | `screenshots/05-route-file.png` — maps GET/POST `/requests` and `/requests/{id}` to controller actions |
| Controller | `app/app/Http/Controllers/TutoringRequestController.php` | `screenshots/05-controller-file.png` — `index`, `create`, `store`, `show` |
| Model | `app/app/Models/TutoringRequest.php` | `screenshots/05-model-file.png` — Eloquent model for tutoring request fields and casts |
| View | `app/resources/views/requests/create.blade.php` | `screenshots/05-view-file.png` — Blade form for a new request |

### 3. Reflection

Laravel made the request path easier to see. I could start in `web.php`, jump to one controller method, then see the model create call and the Blade view it returns. That matched the MVC vocabulary from Week 9 without hunting across a pile of page scripts. What felt new was how much the framework hides: route model binding, validation redirect-back behavior, and Eloquent casts. Until I opened the files, it was not obvious where those pieces lived. The demo helped, but I still need the Lab 7 architecture for the graded course project.

---

## Submission checklist

- [x] Application runs (local evidence; Codespaces blocked by budget 402)
- [x] `lab8-notes.md` answers all Part 2 questions
- [x] MVC workflow traced for POST create → show
- [x] Comparison to Lab 7 + reflection
- [x] Screenshots of running app + route/controller/model/view files
- [ ] Canvas Codespaces link (open from fork after Codespaces budget is restored)
