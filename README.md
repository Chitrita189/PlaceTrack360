# PlaceTrack360

<p align="center">
  <strong>A smarter workspace for placement preparation and career readiness.</strong>
  <br />
  Plan your preparation, track your progress, and keep your placement journey organized in one place.
</p>

<p align="center">
  <a href="https://placetrack360.vercel.app/"><strong>Live Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Chitrita189/PlaceTrack360"><strong>Source Code</strong></a>
</p>

---

## Overview

**PlaceTrack360** is a student-focused placement preparation and progress-tracking platform. It brings essential preparation activities together in one workspace, helping students organize their goals, monitor their progress, and stay consistent throughout their placement journey.

## Features

| Feature | Description |
|---|---|
| **Placement Dashboard** | View an overview of preparation progress and readiness. |
| **DSA Tracker** | Track problem-solving practice and topic-wise progress. |
| **Study Planner** | Organize study tasks, plans, and personal goals. |
| **Skills & Projects** | Keep technical skills and project information organized. |
| **Mock Interviews** | Track mock interview and aptitude preparation. |
| **Student Profile** | Maintain a personal placement-preparation profile. |
| **Cloud Workspace** | Save user workspace data to Supabase and access it after signing in. |

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, Tailwind CSS, JavaScript |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL (JSONB) |
| Data Security | PostgreSQL Row Level Security (RLS) |
| Hosting & Deployment | Vercel |

## How It Works

1. A student opens PlaceTrack360 and signs in using their account.
2. The application loads that student's workspace from Supabase.
3. The student updates preparation activities, goals, and progress.
4. Workspace changes are saved and synchronized with the cloud.
5. The student can return later and continue from the saved workspace.

## Project Structure

```
PlaceTrack360/
├── index.html
├── supabase-config.js
├── supabase/
│   └── schema.sql
├── vercel.json
└── README.md
```

## Getting Started

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Chitrita189/PlaceTrack360.git
   ```

2. Open the project folder in VS Code.
3. Configure the Supabase project details in `supabase-config.js`.
4. Open the folder using **VS Code Live Server** or another local static HTTP server.

> Do not open `index.html` directly using a `file://` URL. Run it through a local HTTP server.

### Supabase Setup

1. Create a Supabase project.
2. Configure the project URL and **publishable key** in `supabase-config.js`.
3. Run the SQL statements in `supabase/schema.sql` in the Supabase SQL Editor.
4. Enable Email authentication under **Authentication → Providers**.
5. Configure the application URL under **Authentication → URL Configuration**.

The application uses Supabase Auth for sign-in and PostgreSQL with Row Level Security (RLS) for user-specific workspace data. Keep database access protected by the provided RLS policies. **Never place a Supabase Secret key or `service_role` key in frontend code or commit one to GitHub.**

## Deployment

PlaceTrack360 is hosted on **Vercel**.

**Live application:** https://placetrack360.vercel.app/

The production deployment is connected to the `full-stack-integration` branch.

## Team Members

- **Chitrita M**
- **Rafeeka J**
- **Aparna G**

---

<p align="center">
  <strong>PlaceTrack360</strong><br />
  Organize your preparation. Track your progress. Move forward with confidence.
</p>
