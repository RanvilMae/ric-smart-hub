# RIC Smart Hub
 
**National member database of the Rural Improvement Clubs (RIC) of the Philippines.**
 
RIC Smart Hub replaces the Google Form national database with an online system where members register themselves, regional administrators approve them, and approved members get a unique RIC member ID and a printable digital ID card once their membership payment is confirmed.
 
> *Home · Family · Community* — Principal office: Agricultural Training Institute (ATI), Diliman, Quezon City
 
---
 
## Contents
 
- [Features](#features)
- [Roles and rules](#roles-and-rules)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration (.env)](#configuration-env)
- [Daily development](#daily-development)
- [How the system works](#how-the-system-works)
- [Pages and routes](#pages-and-routes)
- [Project structure](#project-structure)
- [Useful commands](#useful-commands)
- [Troubleshooting](#troubleshooting)
- [Going live](#going-live)
- [Roadmap](#roadmap)
---
 
## Features
 
**For members**
- Online registration with the same fields as the RIC Google Form, including cascading **Region → Province → City/Municipality → Barangay** dropdowns (complete PSGC data: 18 regions, 102 provinces, 1,642 cities/municipalities, 42,010 barangays).
- RIC organization dropdown filtered by the chosen region / city, with a "My organization is not listed" option.
- Registration status page ("Waiting for approval", approved, or disapproved with the reason).
- Unique member ID: `RIC-{region code}-{year}-{000-000}`, e.g. `RIC-I-2026-000-001`.
- **My account**: details, profile photo upload, proof of payment upload, and a **digital ID card** (CR80 size, front and back) that prints or saves as PDF — unlocked once the payment is confirmed.
- Member dashboard with national and regional counters.
**For regional admins**
- Region dashboard: totals, members per province, most active province, top RIC organizations, top cities/municipalities, latest registrations to review.
- Members list of their region with inline **Approve / Disapprove**.
- **Payments**: view uploaded receipts (image or PDF) and confirm or reject them.
- **Organizations**: add, edit and delete the RIC organizations/clubs of their region (name, PSGC address, description, fields of specialization).
- Their own membership and digital ID (a regional admin is also a member).
**For the super admin (national)**
- National overview: total members, members per region, most active region, top RIC organizations.
- Members of all regions (view-only, except where a region has no active regional admin yet).
- **Regional admins**: promote approved members to regional admin, activate/deactivate, remove the role.
- **Data management → ATI services**: add, edit, hide, reorder and delete the ATI services and their follow-up choices (trainings, scholarships, LSA levels and types) shown on the registration form.
- Payments of all regions.
**General**
- Modern emerald / sunflower light theme (Plus Jakarta Sans), RIC logo, landing page about the RIC.
- Mobile responsive: sidebar becomes a slide-out menu; tables become cards on phones.
---
 
## Roles and rules
 
| Role | Who | Can do |
|---|---|---|
| **Super admin** (`super_admin`) | National office, created by the seeder | Everything nationally; promotes regional admins; manages ATI services |
| **Regional admin** (`regional_admin`) | An approved member promoted by the super admin | Manages **their own region only**: approvals, payments, organizations |
| **Member** (`member`) | Anyone who registers online | Own account, photo, payment, digital ID |
 
Approval rules:
 
1. **Members are approved only by the active regional admin of their region.**
2. If a region has **no active regional admin yet**, the super admin approves its members (and confirms their payments) in that admin's place.
3. **Regional admins are only made from approved members** — the super admin cannot create one from scratch.
4. A regional admin's own membership is handled by the super admin, and is **approved automatically** when they register it.
5. No one approves their own registration or payment.
6. The digital ID unlocks only after the member's **payment is confirmed**.
Setting up a new region: member registers → super admin approves them → super admin clicks **Make regional admin** → from then on that regional admin approves the region's members.
 
---
 
## Tech stack
 
- **Laravel 13** (PHP 8.4) with **Laravel Fortify** (login, registration, email verification, 2FA)
- **Inertia v3** + **Vue 3** (`<script setup lang="ts">`) + **TypeScript**
- **Tailwind CSS v4**, shadcn-vue components, `@lucide/vue` icons
- Built on the official Laravel Vue starter kit (teams edition)
- Database: MySQL (Laragon) or SQLite
---
 
## Requirements
 
- PHP **8.4+** with `pdo_mysql` (or `pdo_sqlite`), `mbstring`, `fileinfo`, `gd`, `zip`, `curl`
- Composer 2
- Node.js 20+ and npm
- MySQL 8 / MariaDB 10.6+ (or SQLite)
- Internet access the first time you seed (the location seeder downloads the PSGC data file from GitHub)
Tested with **Laragon** (Windows) and **Laravel Herd** (macOS).
 
---
 
## Installation
 
```bash
# 1. Get the code and install dependencies
git clone https://github.com/RanvilMae/ric-smart-hub.git ric-smart-hub
cd ric-smart-hub
composer install
npm install
 
# 2. Environment file and key
cp .env.example .env          # Windows CMD: copy .env.example .env
php artisan key:generate
```
 
Edit `.env` (see [Configuration](#configuration-env)), then:
 
```bash
# 3. Database: tables, PSGC locations, ATI services, and the super admin
php artisan migrate --seed
 
# 4. Make uploaded photos visible
php artisan storage:link
 
# 5. Run it
composer run dev              # PHP server + queue + Vite together
```
 
Open http://127.0.0.1:8000 and log in with the `SUPER_ADMIN_EMAIL` / `SUPER_ADMIN_PASSWORD` from `.env`.
 
> **Windows tip:** if `composer install` fails with "Permission denied" while unpacking packages, add a Windows Defender exclusion for the project and Composer cache folders, then run `set COMPOSER_MAX_PARALLEL_HTTP=1` and try again.
 
> **Moved the project to another computer?** Run `rm -rf public/storage && php artisan storage:link` — the storage shortcut does not carry over between Windows and macOS.
 
---
 
## Configuration (.env)
 
```ini
APP_NAME="RIC Smart Hub"
APP_URL=http://127.0.0.1:8000      # must match the address you open, or photos won't show
APP_TIMEZONE=Asia/Manila
 
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ric_smart_hub
DB_USERNAME=root
DB_PASSWORD=
 
# Created by `php artisan db:seed`
SUPER_ADMIN_NAME="National Administrator"
SUPER_ADMIN_EMAIL=you@yourdomain.ph
SUPER_ADMIN_PASSWORD=choose-a-strong-password   # leave empty to generate one (printed once)
 
# Email verification links. Locally "log" writes them to storage/logs/laravel.log
MAIL_MAILER=log
```
 
**PHP upload limits.** Receipts can be up to 5 MB and photos up to 2 MB, so PHP must allow a bit more:
 
```ini
upload_max_filesize = 20M
post_max_size = 25M
```
 
- Laragon: *Menu → PHP → php.ini*
- Herd: *Herd → Settings → PHP → Max file upload size*, or `~/Library/Application Support/Herd/config/php/84/php.ini`
Restart PHP / the dev server after changing them.
 
---
 
## Daily development
 
```bash
composer run dev                 # server, queue and Vite
php artisan route:list           # see all routes
php artisan migrate              # after pulling new migrations
npm run build                    # production assets
```
 
Check a PHP file after editing: `php -l path/to/File.php`.
 
---
 
## How the system works
 
### Member journey
 
1. **Welcome page** → *Register as a member*.
2. **Register**: personal information, address (PSGC dropdowns), RIC membership details, specialization, ATI services availed (with follow-up questions for Training, Scholarship and LSA), and the login (email + password).
3. **Verify email**, then log in → **Waiting for approval** with the new member ID.
4. The regional admin **approves** → the member gets the dashboard.
5. **My account → Photo**: upload a front-facing photo for the ID.
6. **My account → Payment**: choose the mode of payment (GCash, Maya, bank, cash, other), enter reference no., amount and date, and upload the receipt (JPG/PNG/WEBP/PDF, max 5 MB).
7. The regional admin opens the receipt and **confirms** it (or rejects it with a reason; the member can upload again).
8. **My account → Digital ID** unlocks → **Print / Save as PDF** (turn on *Background graphics* in the print window).
### Member IDs
 
Assigned automatically when a member record is created, using `member_code_sequences` with a row lock so two registrations never get the same number:
 
```
RIC-{region code}-{year registered}-{counter as 000-000}
RIC-NCR-2026-000-015
```
 
Existing members without a code: `php artisan ric:assign-member-codes`.
 
### Managed choice lists
 
The registration form reads its option lists from `config/ric.php`. At boot, `RicOptionsServiceProvider` replaces these with the lists the super admin manages in the database:
 
| List | Managed in |
|---|---|
| ATI services (Training, Scholarship, LSA, Internship, …) | `ati_services` |
| ATI trainings, scholarships, LSA levels, LSA types | `ati_service_options` |
 
Training, Scholarship and LSA open follow-up questions, so their names are locked (they can be hidden, not renamed or deleted). Choices already picked by members can only be hidden, not deleted. Renaming a choice also updates the members who picked it.
 
### Organizations
 
Regional admins keep the list of RIC organizations in their region. Members are linked to an organization **by name** (`members.ric_organization` in the same region); renaming an organization updates those members. On the registration form, the organization dropdown shows the region's organizations, narrowed to the chosen city/municipality.
 
### Files and privacy
 
- Profile photos: `storage/app/public/…` (public, via `php artisan storage:link`).
- Payment receipts: **private** storage (`storage/app/private/payments/{member}`), served only through `/payments/{id}/proof` to the member, their region's admin, and the super admin.
---
 
## Pages and routes
 
| URL | Who | Page |
|---|---|---|
| `/` | Everyone | Landing page |
| `/register`, `/login` | Guests | Registration / login |
| `/registration-status` | Members not yet approved | Waiting / disapproved |
| `/{team}/dashboard` | Members | Member dashboard (admins are redirected) |
| `/my-account` | Members, regional admins | Details, photo, payment, digital ID |
| `/my-account/register` | Admins without a membership | Register own membership (auto-approved) |
| `/admin` | Super admin | National overview |
| `/admin/region` | Regional admin | Region dashboard |
| `/admin/members` | Admins | Members list and approval |
| `/admin/payments` | Admins | Payment confirmation |
| `/admin/organizations` | Regional admin | RIC organizations of the region |
| `/admin/admins` | Super admin | Regional admins |
| `/admin/ati-services` | Super admin | ATI services and their choices |
| `/admin/my-account` | Super admin | Admin profile |
| `/locations/...` | Public (JSON) | Provinces, cities, barangays, organizations for the dropdowns |
 
---
 
## Project structure
 
```
app/
  Actions/Fortify/CreateNewUser.php        registration → user + team + pending member
  Concerns/MemberProfileRules.php          validation for the membership form
  Enums/Role.php                           super_admin / regional_admin / member
  Http/Controllers/
    DashboardController.php                routes each role to its dashboard
    MemberAccountController.php            My account, photo, own membership registration
    MemberPaymentController.php            receipt upload and viewing
    LocationController.php                 PSGC dropdown data
    OrganizationLookupController.php       organizations for the registration form
    Admin/OverviewController.php           national overview
    Admin/RegionOverviewController.php     region dashboard
    Admin/MemberController.php             members list, approve / disapprove
    Admin/PaymentController.php            confirm / reject payments
    Admin/RegionalAdminController.php      promote / activate / remove regional admins
    Admin/OrganizationController.php       organizations CRUD
    Admin/AtiServiceController.php         ATI services
    Admin/AtiServiceOptionController.php   trainings, scholarships, LSA choices
    Admin/AccountController.php            admin profile
  Http/Middleware/EnsureUserHasRole.php    `role:` middleware
  Http/Middleware/EnsureMemberIsApproved.php `approved` middleware
  Models/                                  User, Member, MemberPayment, Organization,
                                           AtiService, AtiServiceOption, Region,
                                           Province, City, Barangay
  Providers/RicOptionsServiceProvider.php  DB-managed lists → config('ric')
  Support/MemberCode.php                   member ID generator
  Support/MemberDashboard.php              member dashboard counters
config/ric.php                             default choice lists
database/seeders/
  PhilippineLocationSeeder.php             downloads and loads PSGC data
  SuperAdminSeeder.php                     national super admin from .env
resources/js/
  pages/Welcome.vue                        landing page
  pages/auth/Register.vue                  membership registration form
  pages/account/Show.vue                   My account + digital ID
  pages/member/Dashboard.vue               member dashboard
  pages/admin/...                          admin pages
  components/AppSidebar.vue                role-based navigation
resources/css/app.css                      theme (OKLCH colour tokens)
```
 
---
 
## Useful commands
 
```bash
# Re-create everything from scratch (deletes all data!)
php artisan migrate:fresh --seed
 
# Reload only the PSGC locations
php artisan db:seed --class=PhilippineLocationSeeder
 
# Re-create the super admin from .env
php artisan db:seed --class=SuperAdminSeeder
 
# Give member IDs to records that have none
php artisan ric:assign-member-codes
 
# Who can be promoted? (approved + has a login)
php artisan tinker --execute="foreach (App\Models\Member::with('user','region')->get() as \$m) echo \$m->full_name.' | '.\$m->region?->name.' | '.\$m->status.' | '.(\$m->user?->email ?? 'no login').PHP_EOL;"
 
# After changing .env or config
php artisan optimize:clear
```
 
---
 
## Troubleshooting
 
| Problem | Fix |
|---|---|
| `MissingAppKeyException` | `php artisan key:generate` |
| `Table 'regions' doesn't exist` during migrate | Remove old/duplicate location migrations, then `php artisan migrate:fresh --seed` |
| `Field 'slug' doesn't have a default value` while seeding | `DatabaseSeeder` must **not** use `WithoutModelEvents` (team slugs are made in a model event) |
| `PostTooLargeException` / "The POST data is too large" | Raise `upload_max_filesize` and `post_max_size` in php.ini, restart PHP and the dev server |
| Photo uploads but shows as a broken image | `rm -rf public/storage && php artisan storage:link`, and set `APP_URL` to the address you open, then `php artisan config:clear` |
| Blank page after clicking a new menu item | The page's `.vue` file is missing or misnamed under `resources/js/pages/...`; restart `npm run dev` |
| `Failed to resolve import "@/routes/..."` | Run `php artisan wayfinder:generate` (or restart `npm run dev`); admin pages use plain URLs |
| 403 on My account for a regional admin | The route group must allow `role:member,regional_admin` |
| Route exists in `web.php` but `route:list` doesn't show it | Save the file, then `php artisan route:clear` |
| No one can approve members in a new region | The super admin approves them until the region has an active regional admin |
| Email verification link never arrives locally | With `MAIL_MAILER=log`, open `storage/logs/laravel.log` and copy the link |
 
---
 
## Going live
 
1. `APP_ENV=production`, `APP_DEBUG=false`, real `APP_URL` (https).
2. Real SMTP settings for verification emails.
3. `composer install --no-dev --optimize-autoloader`, `npm ci && npm run build`.
4. `php artisan migrate --force`, `php artisan storage:link`.
5. `php artisan optimize` (config, routes, views cache).
6. PHP upload limits as above; the web server's own body limit too (nginx `client_max_body_size 25M;`).
7. Writable `storage/` and `bootstrap/cache/`.
8. Back up the database and `storage/app` (photos and receipts) regularly.
9. Run a queue worker (`php artisan queue:work`) under a process manager.
---
 
## Roadmap
 
- Import of the existing Google Form responses (26,272 rows, about 25,140 unique members), mapped to PSGC locations, with member IDs by submission year.
- Regional admins correcting member details.
- Automatic photo resizing before upload.
- Membership renewal per year.
---
 
© Rural Improvement Clubs of the Philippines · Agricultural Training Institute
 