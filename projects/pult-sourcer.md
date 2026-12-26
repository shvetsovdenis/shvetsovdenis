# Pult Sourcer | Recruiting operations dashboard

**Creator and product owner · AI-assisted development · In use**

## Problem

Publishing vacancies across Facebook groups makes it hard to track where a post is live, which groups need an update, and what should not be repeated. I needed one workspace for those decisions without losing the option to work manually.

## Solution

Pult Sourcer is a multi-user recruiting platform with role-based access and separate Autopilot queues for each publisher. It brings vacancy planning, a reusable group catalog, publication history, and scheduled work together. A browser extension executes eligible Autopilot tasks in an authorized browser session and reports the result back to the dashboard.

A user signs in to the dashboard and has access based on their role. A publisher represents the Facebook publishing profile and has its own queue.

### Workflow and features

- **Plan work by vacancy.** See which groups are ready to join, publish to, or update. Check the latest post link, follow-up date, and activity history without searching across Facebook tabs.
- **Maintain a shared group catalog.** Import Excel lists, deduplicate by normalized group URL, organize groups by tags, and review imported names against Facebook before accepting replacements.
- **Choose how to execute.** Work manually, use assisted browser actions, or schedule an Autopilot queue for a specific publisher. Queues cover new posts, comment updates, and reposts.
- **Monitor execution.** See planned and running queues, estimated completion and remaining time, and exceptions that need help. Choose whether routine progress is sent to Telegram.
- **Avoid duplicate posts.** An uncertain outcome is flagged for review rather than blindly retried. The queue also distinguishes delayed starts and results that arrive after a task was issued.
- **Hand off campaigns between publishers.** Export a vacancy’s groups to Excel and import them into another publisher’s workspace with the latest post links, publication and update dates, and group status.
- **Work in three languages.** The interface supports Russian, English, and Hebrew.

## My contribution

I created the product around my own sourcing workflow and lead it from requirements and interface design to release priorities and browser-based acceptance testing. One key decision was to treat an unknown publication outcome differently from a confirmed failure: a lost confirmation is not a reason to publish again.

## Architecture

```mermaid
flowchart LR
    User["Sourcer"] --> App["Web dashboard"]
    App --> API["Application API"]
    API --> Data[("Vacancies, group catalog, and post history")]
    App --> Excel["Excel import and export"]
    API <--> Queue["Autopilot queue"]
    Queue <--> Extension["Browser extension"]
    Extension --> Facebook["Facebook groups"]
    Queue --> Telegram["Telegram notifications"]
```

**Stack:** TypeScript, React, Vinext, Chromium browser extension, Cloudflare D1, Telegram, GitHub Actions.

## Results and verification

For a field technician vacancy, a December 8, 2026 export contained **162 unique groups**, including **136 still in use**. I reconciled **144 current post links** against the publication history for the handoff. These are records from one campaign, not a count of new posts, reach, or hires. Acceptance work covers queue scheduling, prevention of duplicate actions, and handling of late results. Production is on Cloudflare; a separate Node.js and SQLite deployment has been rehearsed on Hetzner, but the production migration is not complete.

**Status:** in use. Source code and working data are private.

[Back to projects](../README.md)
