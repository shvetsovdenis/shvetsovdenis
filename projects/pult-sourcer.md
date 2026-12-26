# Pult Sourcer | Recruiting operations dashboard

**Creator and product owner · AI-assisted development · In use**

## Problem

Publishing the same vacancy across Facebook groups makes it hard to track where a post is live, which groups need an update, and what should not be repeated. I needed one workspace for those decisions without losing the option to work manually.

## Solution

Pult Sourcer brings vacancies, a reusable group catalog, publication history, and scheduled work together. A browser extension executes eligible Autopilot tasks in an authorized session and reports the result back to the dashboard.

### Features

- Reusable group catalog with tags, import, and moderation.
- Vacancy-level publication history, post links, and follow-up dates.
- Manual and assisted workflows alongside scheduled Autopilot queues.
- Queue status, recovery, and a review state for uncertain outcomes instead of blind retries.
- Role-based access, Excel exports, and Telegram queue notifications.

## My contribution

I created the product around my own sourcing workflow, defined requirements and release priorities, and led acceptance testing. One key decision was to treat an unknown publication outcome differently from a failed one: the dashboard must show that it needs review, rather than create a duplicate post.

## Architecture

```mermaid
flowchart LR
    User["Sourcer"] --> App["Web dashboard"]
    App --> API["Application API"]
    API --> Data[("Vacancies, groups and history")]
    API <--> Queue["Autopilot queue"]
    Queue <--> Extension["Chrome extension"]
    Extension --> Facebook["Facebook groups"]
    Queue --> Telegram["Telegram notifications"]
```

**Stack:** TypeScript, React, Next.js, Chrome extension, Cloudflare D1, Telegram, GitHub Actions.

## Results and verification

In one 12-day operating period, Pult recorded **78 posts and 199 comment updates**. These figures measure activity, not reach or hires. Acceptance checks cover completed queues, uncertain outcomes, and late responses. A separate hosting candidate has been rehearsed; the production migration is not complete.

**Status:** in use. Source code and working data are private.

[Back to projects](../README.md)
