---
name: gws-calendar
version: 1.0.0
description: "Google Calendar: Create events, manage schedules, find free/busy times."
metadata:
  workspace: business
  extensionKind: integration
  openclaw:
    category: productivity
    requires:
      bins:
        - gws
    install:
      - kind: npm
        package: "@googleworkspace/cli"
        bins:
          - gws
  agent:
    triggers:
      - "calendar"
      - "schedule"
      - "event"
      - "meeting"
      - "google calendar"
---

# Google Calendar (gws calendar)

Manage Google Calendar events, schedules, and availability using the `gws calendar` command.

## Prerequisites

Install and authenticate the gws CLI first (see **[gws](/skills/gws)** skill).

## Events

```bash
# Create event
gws calendar events create --json '{
  "summary": "Team Meeting",
  "": "Weeklydescription sync",
  "start": {"dateTime": "2024-01-15T10:00:00Z"},
  "end": {"dateTime": "2024-01-15T11:00:00Z"}
}'

# List upcoming events
gws calendar events list --params '{"timeMin": "2024-01-15T00:00:00Z", "maxResults": 10}'

# Get event details
gws calendar events get --params '{"eventId": "EVENT_ID"}'

# Update event
gws calendar events patch --params '{"eventId": "EVENT_ID"}' --json '{"summary": "Updated Title"}'

# Delete event
gws calendar events delete --params '{"eventId": "EVENT_ID"}'
```

## Attendees

```bash
# Create event with attendees
gws calendar events create --json '{
  "summary": "Project Review",
  "start": {"dateTime": "2024-01-15T14:00:00Z"},
  "end": {"dateTime": "2024-01-15T15:00:00Z"},
  "attendees": [
    {"email": "alice@example.com"},
    {"email": "bob@example.com"}
  ]
}'

# Add attendee to existing event
gws calendar events patch --params '{"eventId": "EVENT_ID"}' --json '{
  "addAttendees": [{"email": "new@example.com"}]
}'
```

## Availability

```bash
# Find free time
gws calendar freebusy query --json '{
  "timeMin": "2024-01-15T09:00:00Z",
  "timeMax": "2024-01-15T18:00:00Z",
  "items": [{"id": "alice@example.com"}, {"id": "bob@example.com"}]
}'

# Check single calendar
gws calendar events list --params '{"calendarId": "user@example.com", "timeMin": "2024-01-15T00:00:00Z"}'
```

## Recurring Events

```bash
# Weekly recurring meeting
gws calendar events create --json '{
  "summary": "Weekly Sync",
  "start": {"dateTime": "2024-01-15T10:00:00Z", "timeZone": "America/New_York"},
  "end": {"dateTime": "2024-01-15T11:00:00Z", "timeZone": "America/New_York"},
  "recurrence": ["RRULE:FREQ=WEEKLY;BYDAY=MO"]
}'
```

## Calendar Management

```bash
# List calendars
gws calendar calendarList list

# Create calendar
gws calendar calendars insert --json '{"summary": "Project X"}'

# Get calendar metadata
gws calendar calendars get --params '{"calendarId": "user@example.com"}'
```

## Tips

- Always specify time zones for precision
- Use `--dry-run` to preview event creation
- Time format: ISO 8601 (e.g., 2024-01-15T10:00:00Z)
