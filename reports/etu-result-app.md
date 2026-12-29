# Repository Analysis: etu-result-app

- Repository: https://github.com/konneh-hub/etu-result-app
- Branch reviewed: `main`
- Review date: 2026-12-29
- Reviewed head: `d5447efdfad4aa5092f08bcc8ecfa2767ce68d7c`
- Method: GitHub repository metadata/tree, README and static inspection of models, forms, views, URLs, API/serializer, tests and project documentation.
- Runtime status: Not executed. The checked-in tree does not contain the Django settings package referenced by manage.py, so a working startup cannot be confirmed from this checkout.

## 1. Purpose

etu-result-app is an Eastern Technical University student-results management application. It is a Django web application intended to manage students, lecturers, courses and results, with role-oriented admin, lecturer and student dashboards, account registration/email activation and CSV export. A Django REST Framework API is also represented in the source.

## 2. Technology and repository structure

- Python / Django (README says Django 5.x).
- Django ORM and built-in User model.
- Django REST Framework imports and API tests.
- SQLite database file committed as `db.sqlite3`.
- Django templates, Bootstrap CDN and local CSS.
- Windows PowerShell helper scripts.
- Five database migration files.
- Test modules and manual test/check scripts.

Important root files:
- `manage.py`: Django command entry point.
- `models.py`: Lecturer, Student, Course and Result.
- `forms.py`: student, lecturer and admin registration forms.
- `views.py`: dashboards, registration, authentication and management workflows.
- `urls.py`: route declarations.
- `api.py` / `serializers.py`: API surface.
- `tests.py`, `test_form_validation.py`, `test_registration_integration.py`: tests.
- `templates/` and `static/`: UI.
- `management/commands/`: demo-user, role and demo-data commands.

## 3. Core data model and workflows

### Models
- Lecturer has a one-to-one Django User relationship, staff ID, department, assistant flag and many-to-many assigned courses.
- Student has an optional one-to-one User relationship, unique student ID, name, email, program, department, faculty, enrollment date and active flag.
- Course has a unique code, name, credit value, description, semester and active flag.
- Result links a student and course, stores a grade, semester, timestamp and remarks. A unique constraint is declared for student/course/semester.

### Main user flows visible in source
- Public home page routes users toward login/registration.
- Student and lecturer registration forms create Django User accounts and associated profiles.
- Dashboard dispatches authenticated users to admin, lecturer or student dashboards.
- Lecturer dashboard uses assigned courses to calculate result counts.
- Student dashboard retrieves the student's results and computes semester summaries/GPA-like values.
- Management views/templates support CRUD-style student, course, lecturer and result administration.
- The project includes result/student CSV export and a REST API route surface.
- README and email-verification documentation describe token-based account activation; verify the actual flow with tests before relying on it.

## 4. Important findings and risks

### Critical — Django project settings package is absent from the reviewed tree
`manage.py` sets `DJANGO_SETTINGS_MODULE` to `ETU_Ruslts.settings`, but the recursive repository tree contains no `ETU_Ruslts/` package or `settings.py`. It also contains no `requirements.txt`, despite README instructions to install from one. The README refers to an `eturesultapp/` package path, while application modules such as models.py and views.py are at repository root.

**Impact:** The documented `python manage.py ...` commands are not reproducible from the current checked-in tree as inspected. The missing settings/package/dependency files prevent confirmation of installed apps, database configuration, middleware, secret handling and production security settings.

**Recommendation:** Restore/commit the actual Django project package, settings, WSGI/ASGI modules, app package structure and dependency lock/manifest. Ensure imports, app labels, migrations and template/static paths match the committed layout.

### High — role resolution has an unsafe fallback
In `DashboardView.get()`, an authenticated account that is neither a recognized lecturer nor a student is sent to `admin_dashboard()`. A normal authenticated user without a matching profile should not receive administrator dashboard access.

**Recommendation:** Fail closed with an access-denied or role-assignment page. Protect admin routes using explicit staff/superuser or permission checks, and lecturer routes using assigned-course authorization.

### High — student identity resolution is inconsistent
Dashboard lookup uses the Student.user relation in some paths but falls back to matching email in others. Student model has an optional User relation. Email-based identity mapping can be ambiguous or become stale if email changes.

**Recommendation:** Make the Student.user relation the canonical identity mapping, enforce unique verified account association and remove email-only fallback after safely backfilling existing records.

### High — GPA calculation inconsistency
Student.calculate_gpa() weights grade points by course credits, but the student dashboard semester summary sums grade points and divides by number of courses, ignoring credits. These can produce different GPAs for the same results.

**Recommendation:** Use one tested credit-weighted GPA service for cumulative and semester GPA. Define handling of missing grades, repeated courses, withdrawals and semesters.

### High — registration and role assignment require security review
Student and lecturer forms are based on UserCreationForm and create profiles. AdminRegistrationForm sets `is_staff=True`; the form includes a registration_code field, but the inspected form code does not validate that code. Public exposure of an admin-registration route would therefore be unsafe unless separately restricted by the view.

**Recommendation:** Disable public administrator registration or require a server-side invitation/authorization check. Review all registration routes, email activation state, CSRF, throttling and role assignment before deployment.

### Medium — database and generated artifacts are committed
The repository tracks `db.sqlite3` and multiple `__pycache__/*.pyc` files. This risks including local/demo records and generated artifacts in source control.

**Recommendation:** Check whether the SQLite database contains personal/student data before any removal or history rewrite. Add/verify .gitignore and keep production data outside Git. Remove bytecode from tracking.

### Medium — tests contain conflicting/duplicated test definitions
`tests.py` contains repeated method names such as `test_list_students` and `test_create_result` within the same test class. In Python, later definitions replace earlier definitions, so some earlier test cases will not run under those names. Several tests assume API endpoints are publicly accessible, which needs reconciliation with the intended authorization policy.

**Recommendation:** Give every test a unique name, assert permissions explicitly, and run the Django test suite once the project package and dependencies are restored.

### Medium — documentation and implementation may be out of sync
README describes a package layout and optional REST API additions that do not match the current root-level module layout and API files already present. A testing guide reports successful checks, but those results are documentation claims and were not reproduced during this repository inspection.

**Recommendation:** Update README and guides to match the current tree and include reproducible setup, environment variables, database setup, email backend configuration, test commands and deployment guidance.

## 5. Git activity observed

- Commits returned by the GitHub API: 2.
- Pull requests returned: 0.
- Latest commit date: 11 November 2025.
- Commit messages: `Initial commit`, `Add files via upload`.
- Returned author identity: Mohamed Kortu Konneh.

These are observations from the repository's GitHub API results, not evidence of activity outside this repository.

## 6. Recommended remediation order

1. Restore the missing Django project/settings package and dependency manifest; align module/app layout with manage.py and README.
2. Fix the dashboard role fallback immediately so unknown authenticated users cannot reach admin views.
3. Audit every URL/view for explicit role and object-level permissions, especially result/student exports and CRUD operations.
4. Make Student.user the canonical identity mapping and safely backfill existing students.
5. Unify GPA calculation around a credit-weighted, documented service.
6. Validate and restrict administrator creation; verify email activation and account lifecycle.
7. Repair duplicated test method names and add authorization, API, GPA, registration and export tests.
8. Remove generated bytecode from tracking and handle the committed SQLite file carefully after checking for real data.
9. Reconcile documentation and verify the full setup/test/deployment process in a clean environment.

## 7. Overall assessment

etu-result-app is a more developed result-management prototype than a simple CRUD demo: it contains student, lecturer, course and result models; role-specific dashboards; registration forms; migrations; email-verification documentation; exports; API components and tests. However, the missing settings/project package and dependency manifest are fundamental reproducibility gaps. The dashboard's fallback to the administrator dashboard is a serious authorization design flaw, and the GPA calculations are inconsistent.

**Assessment:** Promising functional prototype, but not verified as runnable or production-ready from the current repository snapshot. Resolve the missing project configuration and role authorization before using real academic records.

No application source code was modified. This report is based on static inspection only; no Django server, migration, tests or database operations were run.
