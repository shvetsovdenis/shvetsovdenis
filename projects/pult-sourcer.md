# Pult Sourcer | Recruiting operations dashboard

**Creator and product owner · Multi-month product development · In use**

Pult Sourcer is a multi-user workspace for sourcing candidates through Facebook groups. I built it around my own recruiting work and led its development with AI-assisted tools, from the first manual workflow to scheduled browser automation, release checks, and a rehearsed database restore.

## The problem

One vacancy can be posted in dozens of groups, often from different Facebook profiles. Each group has its own membership status and posting history. A post can be live, waiting for moderation, or simply unconfirmed. Without a shared record, it is easy to update the wrong post, lose the latest link, or publish again after a confirmation goes missing.

I wanted one place to see what had happened, what was due next, and what still needed a human decision. Automation had to fit that workflow without making the manual route disappear.

## How the product evolved

1. **Make the workflow visible.** Start with vacancy cards, a reusable group catalog, a daily work view, and publication history. Give the sourcer a way to correct an entry and keep the latest post link without hunting through browser tabs.
2. **Reduce repetitive work while keeping control.** Import vacancy materials and lists of groups, prepare posts in the browser, and keep the final submit action with the user in assisted mode.
3. **Make scheduled work recoverable.** Add publisher-specific queues, freeze the plan before execution, handle late confirmations, and bring uncertain outcomes back for review rather than guessing.
4. **Make the system maintainable.** Separate permissions and working data, validate releases in a test environment, and rehearse backup recovery before moving production to a new host.

## From vacancy intake to archive

| Step | What Pult supports |
| --- | --- |
| **Prepare a vacancy** | Create a vacancy manually or import a structured DOCX prepared with AI assistance. Review the imported fields, prepare text variants, attach images, and set comment templates separately. |
| **Choose groups and a publishing profile** | Search the tagged shared catalog or import an Excel list. The catalog deduplicates normalized URLs and lets an administrator review name differences before applying replacements. Membership belongs to the selected Facebook profile. A group can be excluded for one vacancy or for the entire publisher without deleting it from the shared catalog. |
| **Work manually, with assistance, or on a schedule** | The daily view shows where to join a group, publish, update an existing post, or return later. In assisted mode the browser extension helps prepare the post, image, or comment, and the user submits it. Autopilot runs scheduled queues for posts, comment updates, and reposts. |
| **Monitor and recover** | See planned and running queues, estimated completion, and tasks that need help. Pause the queue, cancel remaining unsent jobs, recheck uncertain results, and download a run report. Choose whether routine progress is sent to Telegram. |
| **Correct, hand off, or archive** | Undo eligible recording mistakes without deleting the Facebook post. Transfer a vacancy’s group list to another publisher through Excel, retaining the latest post links, dates, and group status. Archive completed vacancies and restore them to active work when needed. |

The interface supports Russian, English, and Hebrew.

## Design decisions and trade-offs

### Share the catalog, not the workspaces

A publisher is a workspace linked to a Facebook publishing profile and its own queue. Several people can collaborate in one workspace, but independent publishers cannot access each other’s vacancies. The shared catalog describes the group; publisher-specific membership, notes, and exclusions describe the working relationship with that group; the vacancy keeps its own publication history. One group can therefore be useful for one campaign without changing what another user sees in theirs.

### Freeze a scheduled job; keep the vacancy editable

A scheduled run captures the selected groups, actions, copy, and images. Editing a vacancy for the next wave does not silently change the instructions for a run that is already scheduled. Within a publisher, a later queue waits for the active one to finish. A late browser confirmation goes back to the original task, not to whichever queue happens to be open now.

### Treat uncertainty as a distinct result

A missing confirmation is not evidence that a post failed. If Pult cannot determine the outcome, it asks for review instead of submitting the same content again. A post awaiting group moderation is also different from a confirmed live post. Run reports and the card history let an operator see that distinction before deciding what to do next.

## My contribution

I created the product, translated recruiting work into requirements, and led interface design, release prioritization, and acceptance checks. I specified what should happen when a queue pauses, the next one is due, a confirmation arrives late, or a user corrects an earlier entry. I worked with AI-assisted development on implementation and used browser tests and real operating cases to distinguish features that worked from features that were only planned or locally tested.

## Architecture

```mermaid
flowchart LR
    User["Sourcer or collaborator"] --> App["Web dashboard"]
    App --> API["Application API and access checks"]
    API --> Catalog[("Shared catalog")]
    API --> Data[("Publisher and vacancy history")]
    App <--> Excel["Excel import and export"]
    API <--> Queue["Publisher-specific Autopilot queue"]
    Queue <--> Extension["Authorized browser extension"]
    Extension --> Facebook["Facebook groups"]
    Queue --> Telegram["Telegram notifications"]
```

**Stack:** TypeScript, React, Vinext, Chromium browser extension, Cloudflare D1, Telegram, and GitHub Actions. The separate hosting rehearsal uses Node.js and SQLite on Hetzner.

## Results and verification

- **Campaign handoff.** A December 8, 2026 export for one field technician vacancy contained **162 unique groups**, of which **136 were still in use**. For the handoff, I reconciled **144 current post links** against the publication history. These are campaign records, not counts of new posts, reach, or hires.
- **Queue acceptance.** Browser checks exercised deferred starts, waiting for the previous queue, and reconciliation of late results. Test runs using synthetic link checks were kept separate from real Facebook publishing.
- **Recovery rehearsal.** A snapshot with **39 tables and 291,639 records** was restored into SQLite on an isolated Hetzner environment. Database integrity and relationships were checked. This proved snapshot recovery, not the production cutover.

**Status:** the application is in use on Cloudflare. The Hetzner production migration is not complete. Source code and working records remain private.

[Back to projects](../README.md)
