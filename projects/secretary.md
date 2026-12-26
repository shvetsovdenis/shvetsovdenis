# Secretary | AI-assisted recruiting operations

**Workflow design and implementation · Human-in-the-loop · In use**

## Problem

A candidate can apply more than once while a recruiter’s decision or question arrives through a different channel. Reading everything in isolation creates duplicate work and makes it easy to miss what actually needs a decision.

## Solution

Secretary reconciles incoming applications and recruiter updates with candidate records in CiVi and a working spreadsheet. It produces a digest of new evidence, unresolved questions, and actions that still need approval.

### Features

- Regular summaries of email, CiVi records, and relevant recruiter messages.
- Repeat handling that distinguishes an unchanged application from a materially updated CV.
- Deferred decisions with a reason and a return date or condition.
- Separate reporting of recruiter questions, even when a status update is already in the digest.
- Explicit approval before referrals and separate tracking of prepared and confirmed submissions.

## My contribution

I designed the operating rules, decision states, digest formats, and approval points. I refine them using cases from daily work: an unchanged repeat is acknowledged without inflating the backlog, while an updated CV is reviewed in the context of the existing application.

## Architecture

```mermaid
flowchart LR
    Mail["Incoming email"] --> Agent["AI-assisted reconciliation"]
    CiVi["CiVi recruiting records"] <--> Agent
    Messages["Recruiter messages"] --> Agent
    Sheet["Working spreadsheet and rules"] <--> Agent
    Agent --> Digest["Digest and proposed decisions"]
    Digest --> Review["Human review and approval"]
    Review --> Referral["Authorized referral"]
    Referral --> Sheet
```

**Tools:** ChatGPT, Gmail, CiVi, Google Sheets, WhatsApp, scheduled checks.

## Results and verification

The workflow is used in day-to-day sourcing. An unchanged repeat can appear in a full digest without becoming a new applicant, backlog item, or referral. A referral is counted as completed only when submission is confirmed. These controls improve the reliability of the work record; they are not a claim about hiring conversion or hours saved.

**Status:** in use. Candidate identities, messages, and working records are private.

[Back to projects](../README.md)
