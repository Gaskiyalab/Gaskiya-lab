# Gaskiya Lab – Laboratory Management System

Web-based laboratory management system for **Gaskiya Lab Medical Diagnostics & Research Laboratories** (*Accurate Results • Better Health • Our Priority*).

A single static page (`index.html`): no build step, no dependencies.

## Features
- Patient search (PID, first/last name, phone) and registration with auto PID (`GMD-00001`)
- Lab request form: Haematology, Micro-Biology, Chemical Pathology & Others, Cytology
- Billing with payments and balances; income report by date range
- Result entry using the lab's own sheets: FBC, Clotting Profile (PT, PTTK, INR), Urinalysis, Widal, Culture + Antibiogram, Seminalysis, chemistry panels
- Units and reference ranges chosen automatically by patient age (infant / child / adult) and sex
- Printable result report (letterhead with lab logo, address and phone numbers; results in tables with units and age/sex reference ranges)
- Admin-only **Manage Tests** page: add new tests (department, price, unit, adult/child reference range) and edit per-test and department prices
- Encounter history and a patient results portal (name or phone lookup of released results)

## Host on GitHub Pages
1. Create a new repository on GitHub (e.g. `gaskiya-lab`).
2. Upload everything in this folder (keep `index.html` at the top level).
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/gaskiya-lab/`.

## Default login
`admin` / `gaskiya123` — change it in `index.html` (search for `gaskiya123`).

## Important limitations
- **No server or database.** Records are stored in the browser (`localStorage`) of the device in use. Staff on different computers do not share data, and patients cannot see results entered on another device. Clearing browser data erases records.
- **Login is not secure.** The password sits in the page source and anyone can read it. Do not store real patient data in this version.
- **Reference ranges** are general textbook values. Have your laboratory director verify them against your analyser/kit inserts and edit them in `index.html` (the `RG` table).
- Patient portal lookup by name alone is easy to guess; use phone + name or PID in production.

## Going live with real patients
Add a backend (e.g. PHP/MySQL, Node + database, or Supabase/Firebase) for shared storage, hashed passwords with proper sessions, per-patient result access (PIN/OTP), and backups. Host that on a server rather than GitHub Pages.

## Structure
```
index.html        the whole application
assets/logo.jpg   emblem (favicon)
assets/banner.png letterhead banner (logo and lab details)
.nojekyll         tells GitHub Pages to serve files as-is
```
