# Lab 8 Notes: Laravel MVC Demo

Repository: https://github.com/alexkinger/peer-tutoring-laravel-demo
(I ran out of codespaces credits so I tested this locally and the repo link is above)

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

Submitting the “Request a session” form posts to `/requests` and runs this route.

### 3. Controller

`app/app/Http/Controllers/TutoringRequestController.php`

For the submit workflow, `store()` validates course, reason, topics, preferred date, and preferred time. When the input is valid, it creates a `TutoringRequest` row and redirects to the details page with a success message. When validation fails, it sends the user back to the form with errors.

### 4. Model

`app/app/Models/TutoringRequest.php`

This Eloquent model represents one tutoring request. Fillable fields: `course`, `reason`, `topics`, `preferred_date`, and `preferred_time`. Casts turn `topics` into an array and `preferred_date` into a date object.

### 5. View / Blade template

`app/resources/views/requests/create.blade.php`

The user sees the request form: course dropdown, preferred date, description textarea, topic checkboxes, preferred time radios, and **Request session**. Validation errors and prior entries can show here after a failed submit. It extends `layouts/app.blade.php` for shared nav and page structure.

### 6. MVC request flow (submit a tutoring request)

1. **Route:** `POST /requests` → `TutoringRequestController::store`
2. **Controller:** `store()` validates the submitted input
3. **Model / database:** `TutoringRequest::create([...])` saves a SQLite row, then the controller redirects to `GET /requests/{id}`
4. **View:** `requests/show.blade.php` shows the saved request details

If validation fails, Laravel returns the create form with errors and does not create a row.

### 7. Compare to the course project (Lab 7)

In Lab 7, routes are separate PHP pages, workflow logic lives in services, data access is PDO repositories, and views are PHP pages plus shared includes. Laravel puts those same jobs in `routes/web.php`, a controller, an Eloquent model, and Blade templates.

**Benefit:** Laravel’s folders and conventions make it easier to find the route, controller, model, and view for one workflow.

**Why we are not converting:** the final project stays on the Lab 7 architecture we already secured and tested. Migrating now would spend time on framework setup instead of finishing required features.

---

## Part 3: Evidence of Completion

### 1. Running application

- `screenshots/01-requests-list.png` — Tutoring requests list with Request #1
- `screenshots/02-request-form.png` — Request a tutoring session form
- `screenshots/03-request-details.png` — Saved request details for Request #1

### 2. One file from each MVC area

| MVC area | File | Evidence |
|----------|------|----------|
| Route | `app/routes/web.php` | `screenshots/05-route-file.png` |
| Controller | `app/app/Http/Controllers/TutoringRequestController.php` | `screenshots/05-controller-file.png` |
| Model | `app/app/Models/TutoringRequest.php` | `screenshots/05-model-file.png` |
| View | `app/resources/views/requests/create.blade.php` | `screenshots/05-view-file.png` |

### 3. Reflection

Laravel made the request path easier to see. I could start in `web.php`, jump to one controller method, then see the model create call and the Blade view it returns. That matched the MVC vocabulary from class without hunting across a pile of page scripts. What felt new was how much the framework hides: route model binding, validation redirect-back behavior, and Eloquent casts. Until I opened the files, it was not obvious where those pieces lived. The demo helped, but I still need the Lab 7 architecture for the graded course project.
