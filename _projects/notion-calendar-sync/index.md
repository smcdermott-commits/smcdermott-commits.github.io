---
layout: post
title: Notion → Google Calendar Sync
order: 2
description: Built a Python integration that turns Notion coursework deadlines into automatically maintained Google Calendar events, with course-aware scheduling and recovery from stale event links.
skills:
  - Python
  - Notion API
  - Google Calendar API
  - REST API Integration
  - GitHub Actions
  - OAuth 2.0
  - Automated Testing
  - Date / Time Parsing
---

## Project Overview

I built this project to solve a small but recurring problem in my own workflow: I organize coursework in Notion, but rely on Google Calendar to plan my week. Copying every assignment over by hand meant duplicate work and an easy way for the two systems to fall out of sync.

The integration makes Notion the source of truth for assignments and keeps Google Calendar updated automatically. A scheduled GitHub Actions workflow runs every two hours, so synchronization does not depend on my laptop being online.

**Repository:** [NotionCalendarSync on GitHub](https://github.com/smcdermott-commits/NotionCalendarSync)

## How It Works

Each Notion assignment stores the ID of its corresponding Google Calendar event. That ID links the two services and lets later runs update an existing event instead of creating duplicates.

- **New assignment:** Creates a Calendar event and saves its event ID to Notion.
- **Changed assignment:** Updates the linked event when its title, deadline, or course changes.
- **Completed assignment:** Deletes the linked event and clears the stored ID.
- **Missing event:** Recreates an event if its saved Google Calendar ID is stale, then writes the replacement ID back to Notion.

## Course-Aware Scheduling

A date-only deadline uses the meeting start time for the linked course on that particular weekday. This matters for courses with different meeting times across the week.

For example, a course can have separate Monday/Wednesday and Thursday schedules:

```text
MW 11:15 AM - 12:00 PM
TH 9:35 AM - 10:50 AM
```

If an assignment has an explicit deadline time in Notion, that time takes priority. If the course does not meet on the due date, the integration uses a 10:00 AM fallback. Date-only events default to 30 minutes.

## Engineering Decisions

### Keeping repeated runs safe

The scheduled workflow runs repeatedly, so creating a fresh event on every run would quickly clutter the calendar. Persisting the Google event ID in Notion makes synchronization idempotent: the same assignment continues to map to the same event.

### Recovering from stale references

A user can delete an event directly in Google Calendar while its ID remains stored in Notion. The integration handles a 404 response by creating a replacement event and updating the Notion record. Other API errors are allowed to surface rather than being mistaken for a missing event.

### Separating logic from API execution

Scheduling and parsing helpers are kept separate from client initialization. Importing the module does not make API requests, which allows core date/time behavior to be tested without live credentials or network access.

### Automating execution securely

GitHub Actions handles the recurring sync. API credentials are supplied through repository secrets or local environment files and are excluded from version control.

## Testing

I added offline unit tests for Notion property parsing, weekday-code parsing, matching a course schedule to a deadline date, event-time construction, and stale Calendar event recovery. The test suite runs independently of live Notion and Google Calendar credentials, and a separate GitHub Actions workflow runs it on pushes and pull requests.

Run the tests locally with:

```bash
python -m unittest discover -s tests -v
```

## What I Learned

- Designing an integration around a persistent identifier makes repeated synchronization predictable and prevents duplicate records.
- Date and time handling becomes more nuanced when one data source stores course schedules and another stores individual deadlines.
- External APIs need explicit recovery paths for state changes that happen outside the integration.
- Separating pure scheduling logic from API clients makes the code easier to test and maintain.
