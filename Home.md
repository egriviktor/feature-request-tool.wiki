# Feature Request Tool (ShareYourIdeas)

Welcome to the official wiki for the **Feature Request Tool** (**ShareYourIdeas**) — a community-driven web application for collecting, upvoting, discussing, and managing product feature ideas.

- **Repository**: [egriviktor/feature-request-tool](https://github.com/egriviktor/feature-request-tool)
- **Live Demo (Netlify)**: [venerable-sunflower-4e4bfe.netlify.app](https://venerable-sunflower-4e4bfe.netlify.app)
- **Quick Setup Guide**: [[Getting Started]]

---

## Overview

**ShareYourIdeas** lets community members submit feature proposals, discover similar existing requests before posting duplicates, vote on priorities with a monthly allowance, and participate in threaded discussions. Administrators get dedicated tools to manage roadmap statuses, merge duplicate tickets, moderate discussions, and export filtered CSV reports.

---

## Features

### Community & User Features

- **Account Registration & Login**: Users can register and sign in via `/register` and `/login`.
- **Submit Feature Requests**: Propose new ideas with a title and detailed description. New submissions start in the `New` status.
- **Automatic Duplicate Detection**: As users type a feature title (3+ characters), up to 3 matching existing requests are surfaced immediately so users can upvote an existing idea instead of creating a duplicate.
- **Monthly Upvote Allowance & Revoking**:
  - Each user receives **5 upvotes per calendar month** (`MAX_UPVOTES_PER_MONTH = 5`).
  - A confirmation dialog explains the monthly limit on a user's first vote.
  - Clicking an already-upvoted request **revokes** the vote and restores it to the user's monthly balance.
- **Filtering, Sorting & Pagination**:
  - Filter requests by status: `All`, `New`, `Accepted`, `In progress`, `Delivered`, `Rejected`.
  - Sort the board by **Votes**, **Feature** (alphabetical / most recent), **Status**, or **Activity** (comment count).
  - Browse with configurable pagination (`25`, `50`, or `100` rows per page).
- **Request Details & Discussions**: Click any request (`/feature/:id`) to view its full description, status, creation date, and comment thread. Official comments from admins are highlighted with an **Admin** badge.

### Administrator Features

- **Admin Portal**: Dedicated sign-in (`/admin/login`) and registration (`/admin/register`) pages with role-based access control and an **Admin** badge in the top bar.
- **Status Management**: Update any request's status directly from its detail page (`New`, `Accepted`, `In progress`, `Delivered`, `Rejected`).
- **Merge Duplicate Tickets**:
  1. Click **Enter Merge Mode** in the Administrative Tools bar on the main board.
  2. Select two or more duplicate feature requests using the checkboxes.
  3. Click **Merge Selected** and choose the **Primary** ticket.
  4. Confirm to consolidate: upvote totals are summed, upvoter lists are deduplicated, all comments are migrated in chronological order, and merged source tickets are removed.
- **Content Moderation**: Permanently delete feature requests (from the main list or details page) or remove individual comments, each protected by a confirmation dialog.
- **CSV Export with Date Filtering**:
  - Filter requests by custom **Start Date** and **End Date**, or use quick shortcuts (`7d`, `14d`, `30d`).
  - Export a UTF-8 (BOM) `.csv` report containing `Title`, `Description`, `Upvotes`, `Status`, `Created At`, and dynamically expanded `Comment 1..N` columns.
  - Includes a fallback manual download link in a confirmation notification.

---

## Application Routes

| Route | Access | Description |
| :--- | :--- | :--- |
| `/` | Authenticated | Main community board, request submission form, and admin controls |
| `/feature/:id` | Authenticated | Feature request detail view, status dropdown (admin), and discussion thread |
| `/login` | Public | Standard user sign-in |
| `/register` | Public | Standard user registration |
| `/admin/login` | Public | Administrator portal sign-in |
| `/admin/register` | Public | Administrator account creation (minimum 6-character password) |

> **Demo Admin Account**: On first load, a default local admin account is pre-seeded (`viktor@example.com` / `1234`) in `AuthContext.jsx` for testing administrative features locally.

---

## Tech Stack

- **Frontend**: React 19, Vite 8
- **UI Library**: Material UI (MUI v7), MUI Icons, Emotion
- **Routing**: React Router v7
- **Animations**: Framer Motion
- **Utilities**: `uuid` for unique request and comment IDs

---

## Project Structure

```text
Feature request tool/
├── public/
│   └── _redirects                  # Netlify SPA fallback rule (/* /index.html 200)
├── src/
│   ├── components/
│   │   ├── CreateRequest.jsx       # Submission form with live duplicate detection
│   │   ├── RequestList.jsx         # Sortable/paginated board & admin Merge Mode
│   │   ├── UpvoteConfirmation.jsx  # First-vote monthly limit notice
│   │   ├── MergeConfirmation.jsx   # Primary ticket picker & consolidation preview
│   │   └── DeleteConfirmation.jsx  # Reusable destructive action confirmation modal
│   ├── contexts/
│   │   ├── AuthContext.jsx         # User/admin authentication & localStorage persistence
│   │   └── FeatureRequestContext.jsx # Global requests, upvotes, comments, merge logic
│   ├── hooks/
│   │   ├── useAuth.js
│   │   └── useFeatureRequests.js
│   ├── pages/
│   │   ├── RequestDetails.jsx      # Detail view, discussion thread & admin moderation
│   │   ├── LoginDirect.jsx
│   │   ├── RegisterDirect.jsx
│   │   ├── AdminLogin.jsx
│   │   └── AdminRegister.jsx
│   ├── App.jsx                     # Router, layout & admin CSV export logic
│   └── theme.js                    # Material UI theme configuration
├── package.json
└── vite.config.js
```

---

## Data Persistence & Known Limitations

All application state is stored client-side in browser `localStorage`:

| Key | Purpose |
| :--- | :--- |
| `feature_requests` | All feature requests, statuses, upvote counts, and comments (seeded with 3 sample items) |
| `auth_user` | Currently active user session |
| `app_users` | Registered user and admin accounts |
| `user_upvotes_history_<email>` | Per-user upvote timestamps used to enforce the 5/month limit |
| `user_has_seen_confirm_<email>` | Tracks whether the user has acknowledged the first-vote modal |

Because persistence uses `localStorage`, data is scoped to the current browser and domain. For multi-user production deployments with shared data and server-side authentication, migrate state persistence to a backend database (such as Firebase, Supabase, or a REST API).

---

## Local Setup & Deployment

See [[Getting Started]] for step-by-step instructions on running the project locally and deploying to Netlify.