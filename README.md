# FindBack

FindBack is a community lost-and-found application. People can report lost or
found items, browse and search active reports, and use ownership claims to
coordinate a verified handover. The project includes separate user and admin
workspaces.

## Features

- Register and sign in with a session stored in a secure, HTTP-only cookie.
- Create, browse, search, filter, edit, and manage lost and found reports.
- Attach up to three item photos to a report using Cloudinary.
- View suggested matches between active lost and found reports. Suggestions
  consider the category, city, text, and incident dates.
- Submit ownership claims for found-item reports. The finder can accept or
  reject a claim; accepted claims use a one-time, time-limited handover code.
- Use admin pages to review reports, manage user access, and monitor claims.
- Keep ownership-verification details private rather than displaying them in
  public report listings.

## Technology

- Next.js 16 App Router and React 19
- JavaScript
- MongoDB with Mongoose
- Tailwind CSS 4
- Zod request validation
- `bcryptjs` password hashing and `jose` signed sessions
- Cloudinary image storage

## Requirements

- Node.js 20.9 or later
- npm
- A MongoDB database (local or hosted)
- A Cloudinary account if you want to upload report photos

## Getting started

1. Install the project dependencies:

   ```bash
   npm ci
   ```

2. Create a file named `.env.local` in the project root and set the variables
   shown below. The values in this example are placeholders; replace them with
   your own local configuration.

   ```dotenv
   MONGODB_URI=mongodb://127.0.0.1:27017/findback
   SESSION_SECRET=replace-with-a-random-value-at-least-32-characters-long

   # Required only when uploading report photos:
   CLOUDINARY_CLOUD_NAME=your-cloud-name
   CLOUDINARY_API_KEY=your-cloudinary-api-key
   CLOUDINARY_API_SECRET=your-cloudinary-api-secret

   # Optional: comma-separated allowed web origins for cross-origin API use.
   # Leave empty when the frontend and API are served from the same origin.
   CORS_ORIGINS=
   ```

   `SESSION_SECRET` must be at least 32 characters. To generate a random value
   locally with Node.js, run:

   ```bash
   node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   ```

   For MongoDB Atlas, use the connection string supplied by Atlas instead of
   the local example and make sure your development machine or deployment
   environment is allowed to connect to the cluster.

   Keep `.env.local` private. It is ignored by Git; do not commit, publish, or
   share real credentials or session secrets. Cloudinary settings are only
   needed for image uploads; report creation without photos does not require
   them.

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server. |
| `npm run lint` | Run ESLint. |
| `npm run build` | Create a production build. |
| `npm run start` | Start the production server after building. |

For a production run, configure the environment variables in the hosting
platform, then run `npm run build` followed by `npm run start`.

## Using the application

1. Create an account or sign in.
2. Browse reports, or create a lost or found report with its category, location,
   incident date, description, and private ownership-verification details.
3. Add optional photos, then review possible matches for your report.
4. For a found item, a signed-in person can submit a claim with evidence. The
   finder reviews the claim; if accepted, the claimant generates a handover
   code and shares it with the finder during the handover.
5. The finder verifies the code to complete the claim and resolve the report.

Newly registered accounts have the regular user role. Admin pages and admin
API routes are restricted to accounts that already have the admin role.

## Application pages

| Path | Purpose |
| --- | --- |
| `/` | Landing page and overview. |
| `/register`, `/login` | Account registration and sign-in. |
| `/reports` | Browse, search, and filter active reports. |
| `/reports/new` | Create a lost or found report (signed-in users). |
| `/reports/[id]` | View report details, claims, or matching suggestions as permitted. |
| `/reports/[id]/edit` | Edit an active report you own. |
| `/dashboard` | View an account's report overview. |
| `/my-reports` | View and manage your reports. |
| `/profile` | View account details. |
| `/admin` | Admin overview. |
| `/admin/reports`, `/admin/users`, `/admin/claims` | Admin management pages. |

## API overview

The API is implemented with Next.js route handlers under `src/app/api`. Most
write and account-specific endpoints require a signed-in session. Admin
endpoints require an admin session.

| Endpoint | Methods | Purpose |
| --- | --- | --- |
| `/api/auth/register` | `POST` | Create a regular user account. |
| `/api/auth/login` | `POST` | Sign in. |
| `/api/auth/logout` | `POST` | Sign out. |
| `/api/auth/me` | `GET` | Get the current account. |
| `/api/reports` | `GET`, `POST` | Search active reports or create a report. Search accepts `search`, `type`, `category`, `city`, `page`, and `limit` query parameters. |
| `/api/reports/mine` | `GET` | List the signed-in user's reports. |
| `/api/reports/[id]` | `GET`, `PATCH`, `DELETE` | View a report; its owner can edit or remove it. |
| `/api/reports/[id]/images` | `POST` | Upload report photos (Cloudinary). |
| `/api/reports/[id]/matches` | `GET` | Get suggested matches for a report you own. |
| `/api/reports/[id]/claims` | `GET`, `POST` | The finder views claims; a signed-in user submits a claim for a found report. |
| `/api/reports/[id]/my-claim` | `GET` | Get the signed-in user's claim for a report. |
| `/api/claims/[id]/decision` | `PATCH` | The finder accepts or rejects a claim. |
| `/api/claims/[id]/handover-code` | `POST` | The claimant generates a handover code for an accepted claim. |
| `/api/claims/[id]/verify` | `POST` | The finder verifies the code and completes the handover. |
| `/api/admin/overview` | `GET` | Get admin dashboard data. |
| `/api/admin/reports` | `GET` | Browse reports for moderation. |
| `/api/admin/reports/[id]` | `PATCH` | Moderate a report. |
| `/api/admin/users` | `GET` | Browse user accounts. |
| `/api/admin/users/[id]` | `PATCH` | Manage a user's account status. |
| `/api/admin/claims` | `GET` | Browse claims. |
| `/api/health/db` | `GET` | Check the MongoDB connection. |

## Project structure

```text
src/
  app/                 Pages, layouts, and API route handlers
    admin/             Admin workspace pages
    api/               Authentication, reports, claims, and admin APIs
    reports/           Report browsing, details, creation, and editing
  components/          Shared interface components
  lib/                 Database, authentication, permissions, uploads, matching
  models/              Mongoose User, Report, and Claim models
  proxy.js             CORS handling for API requests
public/                Static images and icons
```

## Data and privacy notes

- User passwords are stored as hashes, not plaintext.
- Report ownership-verification details and claim evidence are not included in
  ordinary public report responses.
- Use fictional/sample item details while testing. Do not put personal contact
  information, access credentials, or other sensitive information into sample
  reports or screenshots.

## Deployment

Deploy as a Node.js Next.js application. Configure `MONGODB_URI` and
`SESSION_SECRET` in the hosting provider's environment settings. Configure the
three Cloudinary variables if photo uploads are enabled. Set `CORS_ORIGINS`
only when an API client on a different origin needs access; list the exact
allowed origins as comma-separated values. Do not expose server-side secrets as
`NEXT_PUBLIC_*` variables.
