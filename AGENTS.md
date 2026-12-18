# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

Staging2Live is a WordPress plugin for creating, validating, and syncing WordPress staging environments back to production.

## Repository Layout

- `staging2live.php`: Plugin header, constants (`STL_*`), and bootstrap
- `includes/`: Core PHP classes:
  - `class-STL_Admin.php`, `class-STL_Settings.php`, `class-STL_General.php`: Admin screens, settings, and general helpers
  - `class-STL_Database.php`, `class-stl-db-comparer.php`: Database operations and diffing
  - `class-STL_File_Handling.php`, `class-STL_File_Comparer.php`: File copy and comparison
  - `class-STL_URL_Replacer.php`: Search-and-replace for environment URLs
  - `class-stl-synchronizer.php`: Content synchronization between environments
  - `class-STL_Deletion.php`: Staging environment cleanup
- `assets/`: Admin stylesheets, scripts (`admin.js`, `admin.min.js`), and staging config templates (`robots.txt`, `staging-htaccess`)
- `languages/`: Localization files

## Commands

This repository has no Composer or npm build pipeline. Basic verification:

- PHP syntax check: `find . -name '*.php' -print0 | xargs -0 -n1 php -l`

## Conventions and Gotchas

- Follow WordPress security practices carefully: sanitize all inputs, escape outputs, verify nonces and user capabilities (`manage_options`), and use `$wpdb->prepare()` for database queries.
- Be extra cautious with destructive operations (database writes, file deletion, URL replacement) — keep staging and production guards strict.
- If you edit `assets/js/admin.js`, update `assets/js/admin.min.js` if minified assets are enqueued.
- Keep changes focused and minimal. Never commit secrets or environment-specific credentials.
