# 🗺️ Career Studio — User Journey Guide

> **What is this file?**
> This document walks through **every single thing a user can do**, starting from the very first screen they see (the cover/landing page). For each action, it tells you exactly **which file makes it happen**.

---

## Step 1 — The Cover Page (Landing Page)

**URL:** `http://localhost:3000/`
**File:** `app/page.tsx`

This is the first screen a brand-new visitor sees before they log in. Here's what they can do here:

---

### 1.1 Read what the product does

The landing page shows the hero headline, a short description, a 4-card feature bento grid, a 3-step "Analyze → Optimize → Track" workflow section, and a "Built to help you apply smarter" section.

| What the user sees | Where it lives in the file |
|----|---|
| Big headline: *"The studio for your next professional move."* | `app/page.tsx` — `<h1>` inside the Hero `<section>` |
| Feature cards: Intelligent Feedback, Smart Outreach, Visual Tracker, Integrated Profile | `app/page.tsx` — `<section id="features">` bento grid |
| 3-step workflow: Analyze → Optimize → Track | `app/page.tsx` — second `<section>` after features |
| "Built to help you apply smarter" bullets | `app/page.tsx` — "Why Choose Us" `<section>` |
| Final CTA banner: *"Ready to take control..."* | `app/page.tsx` — Final CTA `<section>` |

---

### 1.2 Click "Get Started" (top-right button in the navbar)

**What happens:** User is taken to the Login page.
**File:** `app/page.tsx` → `<Link href="/login">Get Started</Link>` (line ~42–47)
**Where they land:** `app/login/page.tsx`

---

### 1.3 Click "Log In" (top-right, text link)

**What happens:** Same as above — user is sent to the Login page.
**File:** `app/page.tsx` → `<Link href="/login">Log In</Link>` (line ~34–36)
**Where they land:** `app/login/page.tsx`

---

### 1.4 Click "Launch My Studio" (hero section, pink button)

**What happens:** User is taken to the Login page.
**File:** `app/page.tsx` → `<Link href="/login">Launch My Studio</Link>` (line ~68–70)
**Where they land:** `app/login/page.tsx`

---

### 1.5 Click "Explore Features" (hero section, white button)

**What happens:** Page smoothly scrolls down to the features bento grid section on the same page.
**File:** `app/page.tsx` → `<a href="#features">Explore Features</a>` (line ~71–73)
**Where they land:** Still on `app/page.tsx`, but scrolled to `<section id="features">`

---

### 1.6 Click "Initialize My Studio" (final dark CTA banner)

**What happens:** User is taken to the Login page.
**File:** `app/page.tsx` → `<Link href="/login">Initialize My Studio</Link>` (line ~214)
**Where they land:** `app/login/page.tsx`

---

### 1.7 Click footer links (Analyzer, Deep Analysis, Outreach)

**What happens:** User is redirected to those specific tools. Since they are not logged in, the middleware intercepts and redirects them to Login first.
**File (link):** `app/page.tsx` → footer `<Link>` tags (lines ~241–243)
**File (gatekeeper):** `middleware.ts` — enforces that non-logged-in users can't access protected routes

---

## Step 2 — The Login Page

**URL:** `http://localhost:3000/login`
**File:** `app/login/page.tsx`

The user arrives here after clicking any CTA on the cover page.

---

### 2.1 Enter email and password, then click "Sign In"

**What happens:** The form submits credentials to the backend auth API.
**File (form):** `app/login/page.tsx` → `handleLogin()` function (lines ~15–38)
**File (API):** `app/api/auth/login/route.ts` — verifies email + password, creates a session cookie (JWT)
**File (user data):** `models/User.ts` — the MongoDB model that stores user accounts
**File (auth logic):** `lib/auth.ts` — `encrypt()` creates the JWT session token

**On success:** User is redirected to `/dashboard` (or `/onboarding` if first time).
**On failure:** A red error message "Invalid email or password" appears on screen.

---

### 2.2 First-Time User → Onboarding Redirect

**What happens:** If the user has never completed onboarding, after login they are automatically sent to the onboarding wizard.
**File (redirect logic):** `middleware.ts` — checks `payload.isOnboarded` flag (line ~41–43)
**File (onboarding page):** `app/onboarding/page.tsx`
**File (wizard component):** `app/onboarding/components/OnboardingWizard.tsx`

---

### 2.3 Returning User → Dashboard Redirect

**What happens:** If the user has already onboarded, they go straight to the dashboard.
**File:** `middleware.ts` — if session exists and user visits `/` or `/login`, they are sent to `/dashboard` (lines ~35–37)
**File (destination):** `app/dashboard/page.tsx`

---

## Step 3 — The Dashboard

**URL:** `http://localhost:3000/dashboard`
**File:** `app/dashboard/page.tsx`

The dashboard is the user's home base after logging in. Here's what they can do:

---

### 3.1 See their name in the welcome greeting

**What happens:** The dashboard fetches the logged-in user's name from the database.
**File:** `app/dashboard/page.tsx` → `getSession()` + `User.findOne()` (lines ~65–79)
**File (model):** `models/User.ts`
**File (auth):** `lib/auth.ts` → `getSession()`

---

### 3.2 View live stats (Tracked roles, Database status, Latest update, Workflow count)

**What happens:** The page fetches the 5 most recent applications from MongoDB and shows them as mini stat cards.
**File:** `app/dashboard/page.tsx` → `getApplications()` function (lines ~23–38) + `stats` array (lines ~81–99)
**File (model):** `models/Application.ts`

---

### 3.3 Click "Start Analysis" → Go to Resume Analyzer

**What happens:** User is taken to the ATS/AI resume analysis tool.
**File (button):** `app/dashboard/page.tsx` → `<Link href="/analyzer">Start analysis</Link>` (line ~114)
**File (destination):** `app/analyzer/page.tsx`

---

### 3.4 Click "Open Tracker" → Go to Application Tracker

**What happens:** User is taken to the job application tracker.
**File (button):** `app/dashboard/page.tsx` → `<Link href="/applications">Open tracker</Link>` (line ~118)
**File (destination):** `app/applications/page.tsx`

---

### 3.5 Click Quick Action cards (Analyze Resume / Cover Letter / Track Applications)

**What happens:** Each card links to one of the three main tools.
**File:** `app/dashboard/page.tsx` → `quickActions` array (lines ~40–62) and the card `<Link>` renders below
**File (destinations):** `app/analyzer/page.tsx`, `app/cover-letter/page.tsx`, `app/applications/page.tsx`

---

### 3.6 View recent applications list

**What happens:** The last 5 tracked applications are shown with company, role, date, and status badge (Applied / Interview / Offer / Rejected).
**File:** `app/dashboard/page.tsx` → `applications.map()` render (lines ~190–226)
**File (data source):** `models/Application.ts` — MongoDB schema for tracked jobs

---

### 3.7 Navigate using the Sidebar

The sidebar appears on every protected page after login. It has:

| Nav Item | Destination | File |
|---|---|---|
| Dashboard | `/dashboard` | `app/dashboard/page.tsx` |
| Deep Analysis | `/analyzer` | `app/analyzer/page.tsx` |
| Cover Letters | `/cover-letter` | `app/cover-letter/page.tsx` |
| Tracker | `/applications` | `app/applications/page.tsx` |
| Settings | `/settings` | `app/settings/page.tsx` |
| Sign Out | Logs out, goes to `/login` | `app/api/auth/logout/route.ts` |

**File (sidebar component):** `app/components/Sidebar.tsx`
**File (shell that wraps pages with sidebar):** `app/components/AppShell.tsx`

---

## Step 4 — Deep Analysis (Resume Analyzer)

**URL:** `http://localhost:3000/analyzer`
**File:** `app/analyzer/page.tsx`

---

### 4.1 Upload a resume PDF

**What happens:** User picks a PDF file. The frontend sends it to the upload API.
**File (page):** `app/analyzer/page.tsx`
**File (API):** `app/api/upload/route.ts` — receives and processes the PDF
**File (model):** `models/Resume.ts` — stores extracted resume text in MongoDB

---

### 4.2 Paste a job description and run an ATS scan

**What happens:** The page sends the resume text + job description to the AI analyze API. It returns a match score, missing keywords, and suggestions.
**File (page):** `app/analyzer/page.tsx`
**File (API):** `app/api/analyze/route.ts` — calls OpenAI/Gemini, returns structured feedback
**File (model):** `models/Analysis.ts` — saves past scan results

---

### 4.3 View ATS scan results (match score, missing keywords, suggestions)

**What happens:** The results are rendered on the same page after the API responds.
**File:** `app/analyzer/page.tsx` — result rendering section

---

## Step 5 — Cover Letter Generator

**URL:** `http://localhost:3000/cover-letter`
**File:** `app/cover-letter/page.tsx`

---

### 5.1 Generate a cover letter

**What happens:** User enters job details; the AI generates a personalized cover letter.
**File (page):** `app/cover-letter/page.tsx`
**File (API):** `app/api/cover-letter/route.ts` — calls Gemini/OpenAI to write the letter

---

### 5.2 Generate a recruiter outreach message

**What happens:** User gets a personalized LinkedIn-style message for recruiters.
**File (page):** `app/cover-letter/page.tsx`
**File (API):** `app/api/outreach/route.ts`

---

## Step 6 — Application Tracker

**URL:** `http://localhost:3000/applications`
**File:** `app/applications/page.tsx`

---

### 6.1 Add a new job application

**What happens:** User fills in company, role, status, and date. It's saved to the database.
**File (page):** `app/applications/page.tsx`
**File (API):** `app/api/applications/route.ts` — POST handler saves to MongoDB
**File (model):** `models/Application.ts`

---

### 6.2 Update an application's status

**What happens:** User changes the status (Applied → Interview → Offer / Rejected).
**File (page):** `app/applications/page.tsx`
**File (API):** `app/api/applications/route.ts` — PATCH or PUT handler updates the record

---

### 6.3 Delete an application

**What happens:** The application entry is removed from the tracker and database.
**File (page):** `app/applications/page.tsx`
**File (API):** `app/api/applications/route.ts` — DELETE handler

---

## Step 7 — Settings

**URL:** `http://localhost:3000/settings`
**File:** `app/settings/page.tsx`

---

### 7.1 View/update profile information

**What happens:** User can see and edit their account details (name, email).
**File (page):** `app/settings/page.tsx`
**File (API):** `app/api/user/route.ts`
**File (model):** `models/User.ts`

---

## Step 8 — Sign Out

**Triggered from:** Sidebar → "Sign Out" button
**File (button):** `app/components/Sidebar.tsx` → `handleLogout()` function (lines ~30–41)
**File (API):** `app/api/auth/logout/route.ts` — clears the session cookie
**Result:** User is redirected back to `/login`

---

## 🗂️ Quick File Reference Map

| File | Role |
|---|---|
| `app/page.tsx` | Cover / Landing page — the first screen a user sees |
| `app/login/page.tsx` | Login form UI |
| `app/onboarding/page.tsx` | Onboarding wizard for first-time users |
| `app/dashboard/page.tsx` | User's home after login — stats + quick actions |
| `app/analyzer/page.tsx` | Resume ATS analysis + deep AI feedback |
| `app/cover-letter/page.tsx` | AI cover letter + outreach message generator |
| `app/applications/page.tsx` | Job application tracker (add, update, delete) |
| `app/settings/page.tsx` | User profile and account settings |
| `app/components/Sidebar.tsx` | Navigation sidebar shown on all logged-in pages |
| `app/components/AppShell.tsx` | Layout wrapper that adds the sidebar to every page |
| `middleware.ts` | Route gatekeeper — enforces login & onboarding rules |
| `app/api/auth/login/route.ts` | Verifies credentials, creates session cookie |
| `app/api/auth/logout/route.ts` | Clears session cookie and logs the user out |
| `app/api/analyze/route.ts` | Runs ATS + AI analysis on resume vs job description |
| `app/api/upload/route.ts` | Receives and processes uploaded PDF resumes |
| `app/api/cover-letter/route.ts` | Generates cover letters with AI |
| `app/api/outreach/route.ts` | Generates recruiter outreach messages with AI |
| `app/api/applications/route.ts` | CRUD for job applications in the tracker |
| `app/api/user/route.ts` | Reads and updates user profile data |
| `models/User.ts` | MongoDB schema for user accounts |
| `models/Application.ts` | MongoDB schema for tracked job applications |
| `models/Analysis.ts` | MongoDB schema for saved ATS scan results |
| `models/Resume.ts` | MongoDB schema for uploaded resume text |
| `lib/auth.ts` | JWT helpers — `encrypt`, `decrypt`, `getSession` |
| `lib/mongodb.ts` | MongoDB connection helper |

---

## 🎓 Lessons Learned & Concepts Discovered (TCB Project)

Throughout the development and debugging of the **Career Suite AI** project, here is what I learnt, how I learnt it, and the underlying technical details.

---

### 1. LLM Temporal Awareness & Dynamic Prompt Contexts
* **How I Learnt It:** While auditing the AI Resume Analyzer, we found that completed internships from late 2025 to early 2026 were flagged as logical errors or future-dated anomalies.
* **The Concept:** 
  LLMs like Google Gemini have fixed **knowledge cutoffs** (the date when their training data collection ended) and no built-in awareness of the current system clock. To the model, any date beyond its training window appears to be in the future, prompting it to flag valid historical experience as a typo or error.
* **The Technical Solution:** 
  We fixed this in `app/api/analyze/route.ts` by fetching the server's current date and injecting it directly into the AI system context:
  ```typescript
  const currentDate = new Date().toISOString().split('T')[0];
  const prompt = `
  ### ROLE
  You are a dual-mode AI System: 1. ATS Parser. 2. Senior Recruiter.
  
  ### CONTEXT
  The current date is ${currentDate}. Use this date to evaluate all resume timelines...
  `;
  ```
  *Key takeaway:* When building LLM integrations that validate schedules, durations, or dates, always inject the current system time dynamically into the prompt.

---

### 2. High-Availability AI Fallbacks & Exponential Backoff
* **How I Learnt It:** Reviewing and commenting the helper functions in `lib/ai.ts` that query the Gemini APIs.
* **The Concept:** 
  External AI APIs can fail due to rate limits (HTTP 429) or temporary server overload (HTTP 503). To make our application resilient, we implemented a fallback system combined with exponential backoff and jitter.
* **The Technical Details:**
  * **Fallback Chain:** We defined an array of model names in order of preference (e.g., `gemini-flash-latest`, `gemini-2.5-flash`, etc.).
  * **Exponential Backoff:** If an error occurs, we pause execution before trying the next model, calculating the delay with:
    $$\text{delay} = \text{base\_delay} \times 2^{\text{attempt} - 2}$$
  * **Jitter:** We added a random value to the delay to prevent multiple concurrent requests from hitting the fallback servers at the exact same millisecond (preventing "thundering herd" issues).

---

### 3. Edge-Level Auth Interception with Next.js Middleware
* **How I Learnt It:** Tracing the user path from the cover page CTAs to the dashboard, onboarding, and settings pages.
* **The Concept:** 
  Protecting API routes and client views requires validating user state before rendering pages. Traditional database checks inside page components cause layout shifts and slow load times.
* **The Technical Details:**
  * **Middleware Execution:** Next.js `middleware.ts` runs on the Edge runtime, allowing it to inspect and redirect requests extremely fast before rendering occurs.
  * **Cookie Token Inspection:** We used the lightweight `jose` library to decrypt the session JWT token (since heavy Node-native crypto libraries like `jsonwebtoken` are not supported in Edge environments).
  * **Onboarding Logic:** The middleware reads `payload.isOnboarded` to ensure first-time users are strictly redirected to `/onboarding` before accessing the dashboard.

---

### 4. Codebase Commenting & Technical Onboarding
* **How I Learnt It:** Documenting the entire Next.js structure line-by-line with simple, human-friendly comments.
* **The Concept:** 
  Writing software is a collaborative process. Standard code explains *how* a feature works, but comments explain *why* it was written that way.
* **The Technical Details:**
  Adding human-readable commentary across client forms, database models, and API logic reduces onboarding friction and prevents regression bugs when editing core abstractions.

