# Secretary | AI-assisted recruiting operations

**Workflow design and implementation · Human-in-the-loop · In use**

## Problem

Applications, repeat submissions, and recruiter feedback arrive in different places. It's easy to count the same response twice or miss a decision. It’s also hard to see which vacancies are attracting candidates and where more sourcing effort would help.

## Solution

Secretary reconciles incoming applications and recruiter feedback with CiVi and Google Sheets. It turns the same records into scheduled digests for day-to-day decisions and charts for reviewing sourcing performance.

### Features

- Scheduled recruiting digests cover new applications, recruiter feedback, and cases that need attention. Telegram integration delivers updates for review.
- Repeat handling distinguishes an unchanged application from a materially updated CV.
- Deferred decisions have a reason and a return date or condition. Outstanding recruiter questions remain visible even when the candidate's status changes.
- Referrals require explicit approval. Prepared and confirmed submissions are tracked separately.

### Analytics and charts

- **Application volume:** tracks responses by vacancy and distinguishes new applications, repeats, and confirmed referrals.
- **Rejection analysis:** reviews documented recruiter feedback for recurring reasons and keeps unknown reasons separate.
- **Google Sheets charts:** show candidates sent to each recruiter and compare days in publication with candidates sent to recruiters by vacancy.

Together, these views help decide which postings to keep promoting, revisit, or pause. A referral is not counted as a hire, and a response is not attributed to a specific post without evidence.

## My contribution

I designed the operating rules, decision states, scheduled digests, Telegram delivery workflow, reporting metrics, and approval points. I refine them through daily use: for example, an unchanged repeat is visible without inflating the backlog, while an updated CV is reviewed against the existing application.

## Architecture

```mermaid
flowchart LR
    Mail["Incoming email"] --> Agent["AI-assisted reconciliation"]
    CiVi["CiVi recruiting records"] <--> Agent
    Messages["Recruiter messages"] --> Agent
    Sheet["Google Sheets: work records and rules"] <--> Agent
    Agent --> Digest["Scheduled digests"]
    Digest --> Telegram["Telegram updates"]
    Digest --> Review["Human review and approval"]
    Telegram --> Review
    Review --> Referral["Authorized referral"]
    Referral --> Sheet
    Sheet --> Charts["Application, referral, and rejection analysis"]
    Charts --> Sourcing["Sourcing decisions"]
```

**Tools:** ChatGPT, Gmail, CiVi, Google Sheets, Telegram, WhatsApp, scheduled checks.

## Results and verification

The workflow is used in day-to-day sourcing. An unchanged repeat can appear in a full digest without becoming a new applicant, backlog item, or referral. A referral is counted as completed only after the submission is confirmed. Charts keep response volume separate from confirmed referrals, so a busy vacancy is not mistaken for one that yields more candidates for recruiters.

**Status:** in use. Candidate identities, messages, and working records are private.

[Back to projects](../README.md)
