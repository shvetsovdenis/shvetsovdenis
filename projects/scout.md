# Scout | Appointment availability monitor

**Product design and release oversight · AI-assisted development · Deployed**

## Problem

Finding a suitable medical appointment can mean repeatedly checking whether an earlier slot has opened. The earliest appointment is not always useful: sometimes the user needs a date within a specific period.

## Solution

Scout checks the earliest available appointment shown for a monitored doctor. It records the result and sends a Telegram notification when the date meets the user’s rule. Scout does not reserve or change appointments.

### Features

- Scheduled checks and an on-demand check from the dashboard.
- Per-doctor rules for an earlier appointment or an inclusive date range.
- History and status for results that do not trigger a notification.
- Separate monitoring and notification settings for each user.
- Encrypted backups and documented release and recovery procedures.

## My contribution

I defined the monitoring and notification rules and led release decisions. I chose to record a date outside a requested range without notifying the user, while preserving the earlier-appointment behavior for existing monitors.

## Architecture

```mermaid
flowchart LR
    User["User"] --> App["PHP dashboard"]
    App <--> DB[("MariaDB")]
    Cron["Scheduled PHP worker"] --> Feed["Appointment availability source"]
    Cron <--> DB
    Cron --> Rules["Date and notification rules"]
    Rules --> Telegram["Telegram alert"]
```

**Stack:** PHP, MariaDB, cron, Telegram Bot API, Hetzner, GitHub Actions.

## Release and verification

The date-range release preserved the original behavior when no range was selected. Synthetic checks cover both modes. After deployment, the dashboard and scheduled worker were verified; file and database recovery were also tested with isolated copies. Scout sees only the earliest date the source returns, not every slot in a doctor’s calendar.

**Status:** deployed. Source code, account details, and appointment records are private.

[Back to projects](../README.md)
