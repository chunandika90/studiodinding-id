# Studio Dinding website + CMS

Portfolio website and content management system for Studio Dinding, an architecture and interior design studio in Jakarta. The public site runs at [studiodinding.id](https://studiodinding.id).

![Homepage hero, rendered locally from the seed data](docs/screenshots/01-home.jpg)

## At a glance

- **What it is:** Portfolio website and custom CMS for an architecture and interior studio, live at studiodinding.id.
- **Stack:** PHP 8 with PDO (no framework), MySQL/MariaDB, React 18 (UMD) component pages, Apache .htaccess, cPanel hosting.
- **My role:** Built alone: site, CMS, content migration and deployment.
- **How it was built:** Both commits made before the 1 Dec 2026 README update were made with Claude Code (Anthropic's AI coding agent). I set the requirements, then reviewed, tested and shipped each change.
- **Period:** Jul – Nov 2026.

## What problem it solves

The studio's first site was a set of static pages. Every project, team bio, hero slide and phone number was hardcoded in HTML, so any change meant a developer had to edit files and re-upload them.

This repository adds a small PHP + MySQL CMS behind the same design:

- Studio staff edit projects, photos, team, blog posts, partner logos and contact details from an admin panel, without touching code.
- The contact form on the site stores enquiries (with an optional file) in an inbox that staff can work through as tickets.
- Project and article pages get their own `<title>`, meta description and Open Graph tags, so links shared on WhatsApp or Instagram show the right preview and search engines can index each project.

It is built for one studio on cPanel shared hosting, with no build step and no framework on the server.

## Features

Public site (`website/`)

- Homepage with a hero carousel, portfolio grid filtered by category, and partner logos.
- One project page for every project (`/project/<slug>`) with a photo gallery whose layout (1 or 2 columns, aspect ratio) is set per photo in the CMS.
- About page (hero text, team members), Journal list and article pages (`/journal/<slug>`).
- Contact form with an optional JPG, PNG, WEBP or PDF attachment (max 10 MB).
- `sitemap.xml` generated from published projects and articles; `robots.txt`.

Admin panel (`cms/`)

- Session login (bcrypt hashes via `password_hash`), multiple admin accounts. An admin cannot delete their own account.
- Create, edit and delete for hero slides, projects, gallery photos, project categories, team members, blog posts and collaborator logos.
- Single-record forms for the About hero and the contact details (WhatsApp, email, address, Instagram).
- Contact inbox with ticket status (`new`, `in_progress`, `closed`), read flag and a date-range ticket report.
- "Created by / updated by" on each item, taken from the logged-in admin.
- Image upload that checks the real image type with `getimagesize()`, renames files to random names and downscales anything over 2000 px with GD.
- A one-time import ("Setup Sekali Jalan") that reads the content hardcoded in the old `.dc.html` pages and upserts it into the database. It has a dry-run mode.

| Project page | CMS dashboard |
|---|---|
| ![Project page](docs/screenshots/02-project.jpg) | ![CMS dashboard](docs/screenshots/03-cms-dashboard.jpg) |

![CMS project list](docs/screenshots/04-cms-projects.jpg)

The screenshots were taken from a local run with the seed data in `shared/db/schema.sql`; the contact submission in the dashboard is a test entry.

## Architecture

The site and the admin panel are two separate document roots (two subdomains in production). Both include the same `shared/` folder, which sits outside either web root and holds the config, DB connection and helpers.

```mermaid
flowchart LR
    V[Visitor browser] -->|HTML| W["website/<br/>index.html, about.dc.html, blog.dc.html"]
    V -->|"/project/slug, /journal/slug"| SEO["website/project.php<br/>website/blog-post.php<br/>(server-rendered head)"]
    W -->|fetch JSON| PUB["website/api/public/*.php<br/>8 endpoints"]
    A[Admin browser] --> C["cms/index.html<br/>single-page admin"]
    C -->|"fetch JSON + session cookie"| ADM["cms/api/admin/*.php<br/>16 endpoints, require_admin()"]
    PUB --> S["shared/<br/>config.php, auth.php, upload.php,<br/>helpers.php, migrate.php"]
    ADM --> S
    SEO --> S
    S --> DB[(MySQL / MariaDB)]
    ADM -->|image upload| UP["website/assets/img/uploads/"]
    PUB -->|contact attachment| AT["website/assets/uploads/attachments/"]
```

How a page renders:

1. The browser loads a `.dc.html` page. `support.js` loads React 18.3.1 from unpkg and renders the component defined in the page's `data-dc-script` block. `support.js` is a generated file; its TypeScript source (`dc-runtime/`) is not in this repo.
2. Each page starts with its original hardcoded content, then calls `cms-client.js` (for example `CMS.getHomepage()`), which fetches `api/public/*.php`. If the API answers, the state is replaced with database content. If it fails, the call resolves to `null` and the hardcoded content stays on screen.
3. Project and article pages go through PHP first, which looks up the slug and writes the `<title>`, description, canonical URL and Open Graph image into `<head>` before the same client-side page loads.

## Data model

From `shared/db/schema.sql` (11 tables). The `add-*.sql` files are incremental migrations for a database created from an older schema; `schema.sql` already contains all of their columns.

```mermaid
erDiagram
    project_categories ||--o{ projects : "category_id"
    projects ||--o{ project_gallery : "project_id (FK, cascade delete)"
    admin_users ||..o{ projects : "created_by / updated_by"
    admin_users ||..o{ slides : "created_by / updated_by"
    admin_users ||..o{ team_members : "created_by / updated_by"
    admin_users ||..o{ blog_posts : "created_by / updated_by"
    admin_users ||..o{ collaborators : "created_by / updated_by"

    projects {
        int id PK
        varchar slug UK
        varchar name
        enum type "residential, commercial"
        int category_id
        varchar location
        varchar services
        varchar status
        text quote
        varchar seo_title
        varchar seo_description
        varchar cover_img
        int sort_order
        tinyint published
    }
    project_gallery {
        int id PK
        int project_id FK
        varchar img
        varchar span "span 1 or span 2"
        varchar ratio "4/5, 16/8"
        int sort_order
    }
    project_categories {
        int id PK
        varchar name
        varchar slug UK
        int sort_order
    }
    blog_posts {
        int id PK
        varchar slug UK
        varchar title
        varchar excerpt
        mediumtext body
        varchar cover_img
        tinyint published
        date published_at
    }
    contact_submissions {
        int id PK
        varchar name
        varchar email
        text message
        varchar attachment
        enum status "new, in_progress, closed"
        tinyint is_read
        timestamp created_at
    }
    admin_users {
        int id PK
        varchar username UK
        varchar password_hash
    }
    slides {
        int id PK
        varchar img
        varchar title_a
        varchar title_b
        varchar subtitle
        int sort_order
    }
    team_members {
        int id PK
        varchar name
        varchar role
        varchar qualification
        text bio_p1
        text bio_p2
        varchar img
    }
    collaborators {
        int id PK
        varchar name
        varchar logo_img
        varchar url
    }
```

`about_hero` and `contact_info` are single-row tables (`id` is always 1). Only `project_gallery → projects` has a real foreign key; the `created_by`/`updated_by` and `category_id` links are plain columns joined in queries.

Seed data: 5 hero slides, 2 categories, 12 projects, 66 gallery photos, 3 team members, the About hero and the contact details. No admin user is seeded.

## Stack

- PHP 8 with PDO (MySQL driver) and GD. No framework, no Composer dependencies.
- MySQL or MariaDB (InnoDB, utf8mb4).
- Front end: `.dc.html` component pages rendered by React 18.3.1 (UMD from unpkg), plain `fetch` clients (`website/cms-client.js`, `cms/admin-client.js`). Fonts from Google Fonts.
- Apache `.htaccess` for clean URLs (`/about`, `/journal/<slug>`, `/project/<slug>`, `/sitemap.xml`) and for blocking script execution in upload folders.
- Hosting: cPanel shared hosting, deployed by uploading folders (see `others doc/DEPLOY.md`).

## Running it locally

Tested on macOS with PHP 8.3 and MariaDB from Homebrew. Any PHP 8.1+ with `pdo_mysql` and `gd`, and any MySQL 8 or MariaDB 10+, should behave the same, but only the setup above was tried.

1. Create a database and a user (pick your own password):

   ```bash
   mysql -u root -p -e "CREATE DATABASE studiodinding_local CHARACTER SET utf8mb4;
     CREATE USER 'sd_local'@'localhost' IDENTIFIED BY 'choose-a-db-password';
     GRANT ALL ON studiodinding_local.* TO 'sd_local'@'localhost';"
   ```

2. Import the schema and seed data:

   ```bash
   mysql -u sd_local -p studiodinding_local < shared/db/schema.sql
   ```

3. The seed stores image paths relative to the public site (`assets/img/...`). The admin panel runs on a different origin and needs absolute URLs (see "Technical decisions"), so prefix them with your local site URL:

   ```sql
   SET @base = 'http://localhost:8080/';
   UPDATE slides          SET img       = CONCAT(@base, img)       WHERE img       NOT LIKE 'http%';
   UPDATE projects        SET cover_img = CONCAT(@base, cover_img) WHERE cover_img NOT LIKE 'http%';
   UPDATE project_gallery SET img       = CONCAT(@base, img)       WHERE img       NOT LIKE 'http%';
   UPDATE team_members    SET img       = CONCAT(@base, img)       WHERE img       NOT LIKE 'http%';
   UPDATE about_hero      SET img       = CONCAT(@base, 'assets/img/about.jpg');
   ```

4. Create the first admin. `cms/api/setup.php`, which the deploy guide uses for this, is excluded by `.gitignore` and is not in the repo, so generate a bcrypt hash and insert it:

   ```bash
   php -r 'echo password_hash($argv[1], PASSWORD_DEFAULT), PHP_EOL;' 'choose-an-admin-password'
   mysql -u sd_local -p studiodinding_local \
     -e "INSERT INTO admin_users (username, password_hash) VALUES ('admin', '<hash from above>');"
   ```

5. Create the local config (ignored by git):

   ```bash
   cp shared/config.local.example.php shared/config.local.php
   ```

   and set:

   ```php
   'db_host' => '127.0.0.1',
   'db_name' => 'studiodinding_local',
   'db_user' => 'sd_local',
   'db_pass' => 'choose-a-db-password',
   'site_url' => 'http://localhost:8080',
   'site_dir_base' => 'website',   // folder next to shared/ that holds the public site
   'cms_url' => 'http://localhost:8081',
   'cms_dir_base' => 'cms',
   'debug_mode' => true,
   ```

6. PHP's built-in server does not read `.htaccess`, so the clean URLs need a router. Save this outside the repo, for example as `../sd-router.php`:

   ```php
   <?php
   // Mirrors the rewrite rules in website/.htaccess for `php -S`.
   $path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
   $rules = [
       '#^/sitemap\.xml$#' => ['sitemap.php', []],
       '#^/about/?$#' => ['about.dc.html', []],
       '#^/journal/?$#' => ['blog.dc.html', []],
       '#^/journal/([^/]+)/?$#' => ['blog-post.php', ['slug']],
       '#^/project/([^/]+)/?$#' => ['project.php', ['slug']],
   ];
   foreach ($rules as $re => [$file, $params]) {
       if (preg_match($re, $path, $m)) {
           foreach ($params as $i => $name) { $_GET[$name] = urldecode($m[$i + 1]); }
           $full = $_SERVER['DOCUMENT_ROOT'] . '/' . $file;
           if (str_ends_with($file, '.php')) { chdir(dirname($full)); require $full; }
           else { header('Content-Type: text/html; charset=utf-8'); readfile($full); }
           return true;
       }
   }
   return false;
   ```

7. Start both servers from the repo root, in two terminals:

   ```bash
   php -S localhost:8080 -t website ../sd-router.php
   php -S localhost:8081 -t cms
   ```

   - Public site: http://localhost:8080/ (also `/about`, `/journal`, `/project/ry-house`, `/sitemap.xml`)
   - Admin panel: http://localhost:8081/ (log in with the admin from step 4)

The pages need internet access: React and the fonts load from unpkg and Google Fonts.

## Technical decisions visible in the code

- **`shared/` outside both web roots.** Credentials and helpers are never reachable over HTTP. `shared/db/.htaccess` denies access as a second guard in case the folder ends up inside a web root.
- **Paths come from one config file.** `site_dir_base` and `cms_dir_base` tell the code where the site folder is relative to `shared/`. Upload code writes into `<site_dir_base>/assets/img/uploads` even when the request comes from the admin subdomain, because that is the folder visitors are served from.
- **Absolute image URLs everywhere.** The admin panel previews images from another subdomain, so a relative `assets/img/x.jpg` would point at the wrong host. Uploads return `SITE_URL/...` and the importer converts paths with `to_absolute_site_url()`.
- **Slug-based project and article URLs.** Renaming a project in the CMS does not break shared links. The old `project.dc.html` and `blog-post.dc.html` files stay as redirect stubs for links already in circulation.
- **PHP only where crawlers need it.** Bots and link-preview services do not run JavaScript, so `project.php` and `blog-post.php` render the `<head>` on the server and leave the body to the same client-side page.
- **The site keeps working if the API fails.** Every `cms-client.js` call resolves to `null` on error and the page keeps its hardcoded content.
- **Cache busting for shared hosting.** Public endpoints send `Cache-Control: no-store` plus `X-LiteSpeed-Cache-Control: no-cache`, so CMS edits show up right away behind LiteSpeed page caching.
- **Upload hardening.** Image type is checked from file contents, files get random names, and `.htaccess` in both upload folders blocks executing scripts.
- **Re-runnable import.** The importer matches rows by natural key (slide position, project slug, team member name) and updates them instead of inserting duplicates. It also avoids bound `LIMIT/OFFSET` parameters, which some MySQL setups reject with native prepares.

## Limitations and known gaps

- No CSRF tokens and no login rate limiting on the admin API. The session cookie is `HttpOnly` and `SameSite=Lax`, which limits but does not remove the CSRF risk.
- The contact form has no spam protection or rate limit. Attachments are stored under the public site with random file names, so anyone with the URL can download them.
- Only one image size is stored (max 2000 px). There are no thumbnails, and the portfolio grid loads full-size photos.
- No automated tests. A Playwright smoke and accessibility scaffold exists on the unmerged branch `chore/playwright-e2e`.
- The CMS sidebar shows a fixed user name and role instead of the logged-in admin.
- `projects.type` (enum) and `projects.category_id` both exist; categories replaced the enum, but the enum column is still written.
- Pages render on the client with a runtime fetched from unpkg. The site depends on that CDN, and the runtime source (`dc-runtime/`) is not in this repo.
- On first load the homepage requests the literal template strings `{{ p.img }}` and `{{ col.img }}` once, which return 404 before the real data renders.
- `shared/config.local.example.php` ships with `debug_mode => true`; it must be switched off in production.
- The "Setup Sekali Jalan" importer for projects reads `Project - *.dc.html` files from the site root. In this repo those files are under `website/deploy/`, so the project import finds nothing unless they are copied up.

## Repository layout

| Path | What it is |
|---|---|
| `website/` | Public site document root: pages, `api/public/`, images, `.htaccess`. `website/deploy/` is the earlier static build with one HTML file per project. |
| `cms/` | Admin panel document root: `index.html` and `api/admin/`. |
| `shared/` | Config bootstrap, auth, upload, import helpers and `db/` (schema + migrations). |
| `others doc/` | Archive of earlier versions and handover material: `DEPLOY.md` (deploy guide for this site and CMS), `SEO-GUIDE.md`, earlier static builds, a Laravel version of the site (`be-studiodinding.id/`), and presentations. Nothing in it is used by the running site. Zip backups and an unrelated legacy app were removed on 1 Dec 2026. |

`others doc/` holds about 630 of the repo's 900 files.
