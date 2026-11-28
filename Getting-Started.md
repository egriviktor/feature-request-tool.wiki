# Getting Started

This guide covers how to install, run locally, and deploy the **Feature Request Tool (ShareYourIdeas)**. For a full feature and architecture overview, see [[Home]].

---

## Prerequisites

- **Node.js** (v18 or later recommended)
- **npm** (included with Node.js)
- **Git**

---

## Running Locally

1. **Clone the repository**:
   ```bash
   git clone https://github.com/egriviktor/feature-request-tool.git
   cd "feature-request-tool/Feature request tool"
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```
   Open the local URL shown in your terminal (typically `http://localhost:5173`).

4. **Build for production** (optional):
   ```bash
   npm run build
   npm run preview
   ```

---

## Quick Usage Walkthrough

1. **Sign In**:
   - Create a regular account at `/register` and log in at `/login`, **or**
   - Sign in as an administrator at `/admin/login` using the pre-seeded demo account (`viktor@example.com` / `1234`), or create a new admin account at `/admin/register`.
2. **Submit or Upvote Ideas**:
   - Start typing in **What's your idea?** to check for similar existing requests before submitting.
   - Upvote up to **5** requests per calendar month; click an upvoted button again to revoke your vote.
3. **Discuss Requests**:
   - Click any row in the board to open `/feature/:id` and post comments in the **Discussion** section.
4. **Manage as Admin**:
   - Update request statuses on the detail page.
   - Use **Enter Merge Mode** on the main board to consolidate duplicate tickets.
   - Filter by date range (`7d`, `14d`, `30d`, or custom dates) and click **Export** to download a CSV report.

---

## Deploying to Netlify

The repository is pre-configured for **Netlify** hosting (live deployment: [venerable-sunflower-4e4bfe.netlify.app](https://venerable-sunflower-4e4bfe.netlify.app)).

1. In Netlify, choose **Add new site** → **Import an existing project** → **GitHub**, and select `egriviktor/feature-request-tool`.
2. Configure the build settings:
   - **Base directory**: `Feature request tool`
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Branch to deploy**: `main`
3. **SPA Routing**: The project includes `public/_redirects` containing:
   ```text
   /* /index.html 200
   ```
   Vite copies this file into `dist/` during `npm run build` so React Router routes (such as `/login`, `/admin/login`, and `/feature/:id`) resolve cleanly without 404 errors on refresh.
4. Click **Deploy** — future pushes to `main` will trigger automatic redeploys.