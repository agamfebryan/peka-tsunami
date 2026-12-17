# Peka Tsunami

End-to-end tsunami information web application for public education and disaster preparedness.

**Live demo:** https://peka-tsunami.infinityfreeapp.com/

**Portfolio page:** https://agamportfolio-five.vercel.app/projects/peka-tsunami

Team project, 2023. My role: Full-Stack Developer, in a 5-member team.
Method: SRS + SDLC.

This repository is a clone of the original team repository
[`FathanRasyidi/SIMB`](https://github.com/FathanRasyidi/SIMB),
copied to my own account so the project lives under my name.
History is preserved — last commit `57b36ff database`, 80 commits.

## What it does

A web information platform that presents tsunami knowledge in a structured way:
basic knowledge, warning signs, mitigation, and safety steps, so the public
can learn, prepare, and respond to tsunami risks.

Features:

- Tsunami information and disaster education
- Mitigation guide and preparedness guide
- Emergency information
- Interactive content (including the tsunami wave animation)
- News list (`berita.php`, 9 articles)
- Missing-persons data (`data.php`, 6 records)
- Admin pages for managing data (`admin.php`, `inputdata.php`, `login.php`)

## Tech stack

- PHP native
- MySQL
- Tailwind CSS

Note: the portfolio page shows a Laravel icon, but the code in this repo is
PHP native, not Laravel.

## Run locally

Requirements: PHP 8.x and MySQL / MariaDB.

1. Clone this repository.
2. Create a MySQL database, for example `tsunami`.
3. Import `db tsunami.sql` into it. It creates 2 tables:
   `data_tsunami` (266 rows) and `orang_hilang` (6 rows).
4. Update the database connection in these 7 files to your local credentials:
   `index.php`, `data.php`, `berita.php`, `berita-detail.php`,
   `stats.php`, `admin.php`, `inputdata.php`.
   The original code connects to `localhost` with database `tsunami`.
5. Serve the project root with PHP's built-in server or Apache/Nginx,
   then open `index.php`.

## Live deployment

The live demo runs on InfinityFree (free hosting, PHP 8.3):

- URL: https://peka-tsunami.infinityfreeapp.com/
- MySQL host: `sql112.infinityfree.com`, database `if0_43715127_tsunami`
- The 7 PHP files on the live server point to those InfinityFree credentials,
  not to the local defaults above. Do not commit live credentials to this repo.

Free-account note: InfinityFree suspends an account with fewer than
5 hits in 30 days, so visit the demo link occasionally to keep it active.

## Security note

Change the default admin credentials before sharing the demo publicly.
