<p align="center">
  <img src="assets/banner.png" alt="Formora: build forms, collect responses, print branded PDFs" width="100%">
</p>

<h1 align="center">Formora</h1>

<p align="center"><b>Build forms. Collect responses. Print branded PDFs.</b></p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-f7df1e?logo=javascript&logoColor=black">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3ecf8e?logo=supabase&logoColor=white">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-lightgrey">
  <img alt="Responsive" src="https://img.shields.io/badge/UI-mobile%20ready-1a73c7">
</p>

> **Short description:** Formora is a lightweight form builder. Design a form, share a link, collect responses with photo uploads, read them as Google-Forms-style charts, and get a print-ready A4 PDF (logo watermark, letterhead, blank signature space) for every submission. Plain HTML/CSS/JavaScript on the front, Supabase on the back.

---

## Table of contents

[About](#about) · [Screenshots](#screenshots) · [Features](#features) · [Field types](#field-types) · [How it works](#how-it-works) · [Page URLs](#page-urls) · [Quick start (demo mode)](#quick-start-demo-mode) · [Supabase setup](#supabase-setup) · [Sharing access](#sharing-access) · [The PDF](#the-pdf) · [Data model](#data-model) · [Security](#security) · [Project structure](#project-structure) · [Customising](#customising) · [Limitations](#limitations) · [বাংলায় সংক্ষেপে](#বাংলায়-সংক্ষেপে)

## About

Many organisations (university departments, clubs, small businesses) need two things from a form: **collect structured answers**, and **end up with a proper printed document**: an application form with the organisation's letterhead, the applicant's photo, and room for a hand signature. Google Forms covers the first part but not the second.

Formora does both. An admin builds a form once (organisation details, logo, fields). Anyone with the link can fill it in from a phone or computer, preview the PDF, and submit. The submission is stored, the photo is saved as its own image file, and a branded **A4 PDF** is generated on the spot with the **organisation logo as a watermark**. The admin sees every answer in a table, **charts per question**, a detail view with the photo, and can export a PDF report or a CSV with links to the images.

There is **no server to run and no build step**: the whole front end is static files that can be hosted on GitHub Pages, Netlify, Vercel or any static host. The back end is a free-tier **Supabase** project (Postgres database, authentication, private file storage) protected by Row Level Security, so every admin only ever sees their own forms.

## Screenshots

| Dashboard | Responses with charts |
|---|---|
| ![Dashboard](assets/screens/dashboard.png) | ![Responses](assets/screens/responses.png) |

| Form builder | Public form |
|---|---|
| ![Builder](assets/screens/builder.png) | ![Public form](assets/screens/form.png) |

| Generated PDF | Sign in / Sign up |
|---|---|
| ![PDF](assets/screens/pdf.png) | ![Login](assets/screens/login.png) |

**On a phone**

![Mobile](assets/screens/mobile.png)

## Features

**Form builder**
- Organisation details: name, form title, address, phone, email, website, footer text.
- Company **logo**: shown on the form and used as the PDF **watermark**.
- Optional form **banner** (1200 × 300, 4:1; other images are cropped to fit), a short description under the title, and a custom **thank-you message**.
- **11 field types**, required toggle, edit, delete and ↑ ↓ re-ordering; the order is the order in the form and in the PDF.
- **Survey mode:** respondents do not see the PDF preview/download buttons (answers are still saved).
- Draft / Published status; copy or open the public link from the dashboard.

**Public form (no login for respondents)**
- Works on any device; photos are resized and compressed in the browser before upload.
- Live **PDF preview** before submitting, and a PDF copy to download afterwards.
- Required-field, email, number, date and choice validation in the browser **and again in the database**.
- Double-submit protection and a hidden honeypot field against simple bots.
- Link to the privacy policy (`privacy.html`).

**Responses (admin)**
- Table with **search** and a **date range filter**.
- **Summary charts**, like Google Forms: pie charts (radio, dropdown), bars (checkbox), column charts (scale, responses per day), min / average / max (number), answer lists (text), photo thumbnails.
- Click a row for the **full response**, including the uploaded photo (click to enlarge) and a button to open the saved PDF.
- **Download PDF:** all (filtered) responses as a report (landscape when there are many columns, with the logo watermark).
- **Download CSV:** every answer plus a **link to each image and PDF** (links are signed and stay valid for 7 days).

**Accounts and sharing**
- Sign up with email + password and a **6-digit email verification code**, sign in with password, **forgot password** by emailed code, or **Continue with Google**.
- Each user has their **own dashboard** and sees only their own forms and responses.
- **Share a form** with other people by email as **Viewer** or **Editor** (see [Sharing access](#sharing-access)).

**Everything else**
- **Page URLs:** every screen has its own address, the browser/phone **Back** button works, links can be bookmarked or shared, and the logo always returns home.
- Fully **responsive**, tested at 360 px and 390 px wide: no sideways scrolling, tables scroll inside their card.
- **Demo mode** (no back end): try everything with data kept in your browser.

## Field types

| Type | What the respondent sees | In the PDF | In the charts |
|---|---|---|---|
| Text, Long text | single / multi-line input | answer | list of answers |
| Number | numeric input | answer | min, average, max + list |
| Email | email input (validated) | answer | list |
| Date | date picker | answer | list |
| Dropdown, Radio | one choice | answer | pie chart |
| Checkbox | several choices | comma separated | bar chart |
| Linear scale | 1 … N buttons | number | column chart + average |
| Photo | image upload (JPEG after resize) | placed to the right of the answers | thumbnails; separate image file |
| Signature | *not shown to the respondent* | **blank space + line + label** for a hand signature | none |

## How it works

```mermaid
flowchart LR
  A[Admin signs in] --> B[Builds form<br/>logo, fields, banner]
  B --> C[Publishes<br/>public link]
  C --> D[Respondent fills in<br/>and uploads a photo]
  D --> E[Browser creates<br/>branded A4 PDF]
  E --> F[(Supabase<br/>database + private storage)]
  F --> G[Admin: table, charts,<br/>photos, PDF / CSV export]
```

1. The admin signs in and builds a form; it is stored in the `forms` table.
2. The public page (`form.html?id=…`) reads **only that one published form** through a database function.
3. On submit the browser renders the PDF (html2canvas + jsPDF), uploads the PDF and each photo to **private storage**, and calls the `submit_response` database function, which re-validates every answer before saving.
4. The admin reads responses through Row Level Security; PDFs and photos are opened with short-lived **signed URLs**.

## Page URLs

The admin app uses hash routes, so it works on any static host and needs no server rewrite rules.

| URL | Screen |
|---|---|
| `index.html` or `index.html#/` | Dashboard |
| `index.html#/new` | New form |
| `index.html#/edit/<formId>` | Edit a form |
| `index.html#/responses/<formId>` | Responses and charts |
| `form.html?id=<formId>` | Public form (what respondents open) |
| `privacy.html` | Privacy policy |
| `index.html?login` | Preview the sign-in screen in demo mode |

## Quick start (demo mode)

No account, no back end:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python -m http.server 5500        # or use VS Code "Live Server"
# open http://localhost:5500/index.html
```

While `SUPABASE_URL` in `js/common.js` is not set, Formora runs in **demo mode**: forms and responses are kept in the browser's `localStorage`, so links only work in the same browser. Use it to try the builder, charts and PDF. Serve it over `http://localhost`, because some browsers block storage on `file://`.

## Supabase setup

You need a free [Supabase](https://supabase.com) project and a static host.

**1. Create the project.** New project → note the **Project URL** and the **anon public key** (Project Settings → API).

**2. Create the database.** Open **SQL Editor**, paste the whole of [`supabase/schema.sql`](supabase/schema.sql) and press **Run**. Run it **once, on a new project**. It creates the tables, security rules, functions and the private `pdfs` storage bucket, including sharing and image storage.

Already running an older version? Run only what you are missing, in this order:

| File | Adds |
|---|---|
| `supabase/update_open_signup.sql` | any signed-in user can create forms |
| `supabase/update_v6_survey.sql` | scale field, description, banner, survey mode, settings |
| `supabase/share_access.sql` | share a form as Viewer / Editor |
| `supabase/update_v7_images.sql` | photos stored as separate image files |

**3. Turn on sign-in.** Authentication → Providers:
- **Email:** enabled, "Confirm email" on, OTP length 6.
- **Google** (optional): create an OAuth client in Google Cloud Console, add `https://<project-ref>.supabase.co/auth/v1/callback` as the redirect URI, paste the client ID and secret.

**4. Put the code in the emails.** Formora asks users to type a 6-digit code, so in Authentication → Emails → Templates the **Confirm signup** and **Reset password** templates must contain `{{ .Token }}`, for example:

```html
<h2>Your Formora code</h2>
<p>Your verification code is: <b>{{ .Token }}</b></p>
```

**5. Tell Supabase your site address.** Authentication → URL Configuration: set **Site URL** and add the same address (and `http://localhost:5500` for testing) to **Redirect URLs**.

**6. Connect the front end.** Edit the top of `js/common.js`:

```js
const SUPABASE_URL = "https://xxxxxxxx.supabase.co";
const SUPABASE_ANON_KEY = "your-anon-public-key";
```

**7. Publish the folder** to GitHub Pages, Netlify, Vercel or any static host. There is nothing to build.

> Supabase's built-in email service only allows a few emails per hour. Before real use, add your own SMTP server (Project Settings → Authentication → SMTP).

## Sharing access

The owner opens **Share** on a form card, enters an email and picks a role.

| | Owner | Editor | Viewer |
|---|:-:|:-:|:-:|
| See the form and its responses, open PDFs and photos | ✅ | ✅ | ✅ |
| Edit the form (and publish / unpublish) | ✅ | ✅ | ❌ |
| Share the form with others | ✅ | ❌ | ❌ |
| Delete the form or responses | ✅ | ❌ | ❌ |

The person must sign in with **the same email**; the form then appears on their dashboard with a "Shared · Editor / Viewer" badge. No invitation email is sent automatically, so tell them yourself. These rules are enforced by the database, not just hidden buttons.

## The PDF

- **A4 portrait, multi-page.** Pages break between rows, never through a line of text. "Page 1 / 2" at the bottom.
- **Letterhead:** logo, organisation name and form title, a rule underneath.
- **Answers** in a two-column list; the **photo sits to the right** of the answers.
- **Logo watermark** centred on every page at 8 % opacity, behind the text.
- **Signature space:** each signature field leaves blank room, a line and the label, so the PDF can be printed and signed by hand.
  - 1 signature → right · 2 → left and right · 3 → left, centre, right · more → rows of three.
- **Footer:** address, `Phone | Email | Web`, and your footer text.
- The pages are rendered as images, so **Bengali (and any other script) is displayed exactly as typed**; the trade-off is that the text in the PDF cannot be selected or copied.
- The admin's **responses report** uses the same letterhead and watermark and switches to landscape when there are more than four columns.

## Data model

| Table / bucket | Purpose |
|---|---|
| `forms` | one row per form: owner, organisation details, `fields` (JSON), status, `logo`, `banner`, `description`, `settings` |
| `responses` | one row per submission: `data` (answers), `files` (image paths), `pdf_path`, unique `sub_id` |
| `form_shares` | who a form is shared with (`email`, `role`) |
| `admins` | optional allow-list (only used if you switch `is_admin()` to allow-list mode) |
| Storage bucket `pdfs` (private) | `<form>/<submission>.pdf` and `<form>/<submission>/<field>.jpg` |

Database functions: `get_public_form`, `submit_response` (public, validated), `is_admin`, `form_role`, `is_published`, `my_email`, `keep_owner`.

## Security

- **Row Level Security** is on for every table; users can only read and change forms they own or that were shared with them.
- Anonymous visitors can **only** read one *published* form (through `get_public_form`) and submit through `submit_response`. They cannot list forms, owners or responses.
- `submit_response` **re-validates** required fields, types, choices, lengths and file paths on the server; the browser checks are only for convenience.
- Uploads go to a **private** bucket (8 MB limit, PDF and JPEG only), only into the folder of a published form. PDFs and photos are opened with **signed URLs** that expire (1 hour in the app, 7 days in CSV exports).
- All user text is HTML-escaped before it is displayed; CSV cells that start with `=`, `+`, `-` or `@` are neutralised.
- The **anon key** in `js/common.js` is meant to be public; protection comes from the rules above. **Never put the `service_role` key in the front end or in the repository.**
- Because respondents' answers are personal data, keep `privacy.html` accurate for your organisation.

## Project structure

```
.
├── index.html              # admin app (dashboard, builder, responses)
├── form.html               # public form
├── privacy.html            # privacy policy
├── css/style.css           # all styles (responsive)
├── js/
│   ├── common.js           # config, Supabase layer, demo-mode storage, helpers
│   ├── admin.js            # admin UI, routing, charts, exports, sharing
│   └── form.js             # public form, PDF generation, submit
├── supabase/
│   ├── schema.sql          # full database for a new project
│   └── update_*.sql, share_access.sql   # upgrades for existing projects
├── logo/                   # Formora logo files
├── assets/                 # README banner and screenshots
└── favicon.*, apple-touch-icon.png
```

Libraries (loaded from a CDN, nothing to install): [supabase-js](https://github.com/supabase/supabase-js) 2.45, [html2canvas](https://html2canvas.hertzen.com/) 1.4, [jsPDF](https://github.com/parallax/jsPDF) 2.5.

## Customising

- **Brand text in the footer:** `BRAND_TEXT` in `js/common.js`.
- **Colours and sizes:** the CSS variables at the top of `css/style.css`.
- **Formora's own logo and icons:** the files in `logo/` and `favicon*`.
- **Who may sign up:** by default anyone can create an account and manage their own forms. To restrict it to a list, switch `is_admin()` to the commented line in `schema.sql` and add emails to the `admins` table.

## Limitations

- No automatic invitation email when a form is shared (needs an email service and a Supabase Edge Function).
- Respondents cannot edit a submission afterwards; the form has no per-respondent login.
- Photos are saved as JPEG (resized to 700 px); the PDF is image-based (text not selectable).
- Signature fields are intentionally blank in the PDF; signatures are not collected digitally.
- Editors can publish or unpublish a form.
- Hash-based URLs (`#/…`) keep hosting simple; they are not indexed by search engines (admin pages are private anyway).
- Supabase free-tier limits (database size, storage, email) apply.

## বাংলায় সংক্ষেপে

**ফর্মোরা** একটি ফর্ম বিল্ডার। এডমিন ফর্ম বানায় (লোগো, প্রতিষ্ঠানের তথ্য, বিভিন্ন ধরনের ফিল্ড), লিংক শেয়ার করে, আর যে কেউ লগইন ছাড়াই ফর্ম পূরণ করে ছবি আপলোড করতে পারে। জমা দিলেই লোগো **ওয়াটারমার্কসহ A4 PDF** তৈরি হয়, যেখানে ছবি থাকে এবং **হাতে সই করার ফাঁকা জায়গা** থাকে। এডমিন রেসপন্স টেবিলে দেখে, **Google Forms-এর মতো চার্ট** পায়, ছবিসহ পুরো তথ্য খুলে দেখে, আর PDF বা CSV (ছবির লিংকসহ) নামায়। প্রত্যেক ব্যবহারকারী শুধু নিজের ফর্ম দেখে, চাইলে ইমেইল দিয়ে অন্যকে Viewer বা Editor হিসেবে শেয়ার করা যায়। ব্যাকএন্ড ছাড়া ডেমো মোডেও চালিয়ে দেখা যায়।

---

<p align="center">Built by <b>Onu- অণু</b> · <a href="mailto:onu.creates@gmail.com">onu.creates@gmail.com</a></p>

<p align="center"><sub>No license file is included yet. Add a <code>LICENSE</code> file of your choice before others reuse the code.</sub></p>
