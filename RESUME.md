# Samir Karavadara

**Python Backend Developer** · Django · Flask · FastAPI · REST APIs

Ahmedabad, India · [karavadarasamir92@gmail.com](mailto:karavadarasamir92@gmail.com) · [GitHub](https://github.com/samir00777) · [LinkedIn](https://www.linkedin.com/in/samir-karavadara-120341329) · [Portfolio](https://samir-zeta.vercel.app)

## Profile

Python backend developer and B.Tech Computer Science student with internship experience building full Django applications at BrainyBeam. Hands-on with Django, Flask, FastAPI and REST APIs, including payment-gateway integration, role-based authentication, OTP and email flows, and secure data handling. Familiar with deploying APIs using Docker, local servers, port forwarding and DNS. Looking for a Python developer internship.

## Technical skills

- **Python stack:** Python (primary), Django, Django REST Framework, Flask, FastAPI
- **Backend:** REST API design, ORM and data modelling, JWT / bcrypt / OTP authentication, role-based access control, Razorpay payments, SMTP email, database transactions
- **Databases:** MySQL, PostgreSQL (Supabase), SQLite, MongoDB
- **Deployment and DevOps:** Docker, Python venv, local server deployment, port hosting and port forwarding, domain and DNS configuration, API deployment, GitHub Actions CI
- **Tools:** Git, GitHub, VS Code, Swagger UI, Django TestCase
- **Other languages:** Java, JavaScript, SQL

## Experience

### Python Django Developer Intern · BrainyBeam · 2026

- Built and delivered 4 Django projects: a classifieds marketplace, a blood bank system, a driving-school platform and a full e-commerce store with a seller portal (Balmoral Running).
- Wrote 10,000+ lines of Python across Django apps covering models, views, forms, authentication, payments and admin analytics.
- Worked in a professional Git workflow with feature branches, pull requests and a clear commit history.

## Internship projects

### PreLoved, pre-owned classifieds marketplace · Django 5, Razorpay, SQLite / PostgreSQL, Bootstrap

- Built a 6-app Django marketplace (ads, auth, payments, profiles, pages, custom admin) for buying and selling used cars, electronics, furniture and more.
- Integrated Razorpay "featured ad" plans (₹99 / ₹249 / ₹599) with HMAC-SHA256 signature checks, webhooks and atomic, row-locked payment updates.
- Built a "Request a Call" lead system that hides seller phone numbers and emails sellers over SMTP; sellers track leads and mark them contacted.
- Secured the app with HTML sanitisation against stored XSS, open-redirect checks and Pillow image validation (3–10 photos, max 10 MB).
- Added a custom admin analytics dashboard with moderation tools and CSV exports.

### Balmoral Running · Django 5, SQLite, AJAX, Tailwind (client project)

- Built a full e-commerce store and seller platform for a Canadian running-apparel brand (46 products, 292 size and colour variants, collections, lookbook and press pages).
- Wrote a synonym-based live search ("singlet" also finds "tank top") that matches across 9 product fields, served as a JSON autocomplete API.
- Built a cart service where guest carts merge into the user's account on login without losing items; checkout is gated behind login (HTTP 401).
- Atomic checkout with transaction.atomic() that creates orders, snapshots order items and logs viewed → cart → purchased history; printable invoices.
- Seller portal with a custom @seller_required decorator, admin-approved sellers, product CRUD and order tracking; 31 automated tests.

### Blood Bank Management System · Django, SQLite, Bootstrap

- Three roles (admin, donor, patient) with role-based access and separate dashboards.
- Blood stock management for 8 blood groups; requests and donations with a Pending / Approved / Rejected workflow and paginated history.
- Email OTP password reset with 6-digit codes and a 10-minute expiry; atomic registration of user and profile.
- Wrote 75 unit tests with Django TestCase and a custom management command to seed test data.

### PassDrive, UK driving-school management system · Django REST Framework, React + TypeScript, GitHub Actions

- Set up a monorepo for a Django REST backend plus a public website and student, staff and admin panels.
- Built the public website (courses, lesson booking, postcode coverage checker, GDPR cookie banner, SEO) with an API client ready for Django REST (CSRF and CORS).
- Added a GitHub Actions CI pipeline (lint, tests, production build) and pre-commit hooks.

## Other projects

### GainzFit, gym-chain platform (in progress) · Django 5.2, HTMX, Chart.js, Leaflet

- One platform for visitors, members, trainers, front desk, branch managers and admins: joining, check-in, class booking, workout and food logs, progress and staff tools.
- 22 Django apps and 808 automated tests (December 2026).

### Task Management REST API · FastAPI, MySQL, JWT, bcrypt

- REST API for user registration, login and task create and delete, with auto-generated Swagger docs.
- bcrypt password hashing and JWT (HS256) tokens with a 1-hour expiry; users can delete only their own tasks.

### Secure Complaint Management System · Flask, Supabase (PostgreSQL), SMTP

- Complaint portal for students, teachers and department heads with phone or email login and email OTP verification.
- Routes each complaint to the chosen authority, stores it in Supabase and sends email updates; complaints are processed in first-in, first-out order.

### Blinkit-style E-commerce · Java (OOP)

- Console e-commerce app modelling browsing, cart, order and delivery with inheritance; mini-games award discounts of up to 15%.

More on GitHub: CineBook-AI (movie booking with Django, MongoDB and the TMDb API), PrintNest (3D-printing e-commerce platform) and Setu (offline voice-controlled PC assistant in Python, in progress).

## Education

**B.Tech, Computer Science and Engineering** · LJ University, Ahmedabad · 2024–2028

## Certifications

- Exploratory Data Analysis for Machine Learning · IBM
- Introduction to HTML, CSS & JavaScript · IBM
- Inheritance and Data Structures in Java · University of Pennsylvania
- Introduction to Java · LearnQuest
