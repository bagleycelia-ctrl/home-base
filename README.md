# home base

A planner that reads your Google Calendar, keeps your to-do list, and fits homework into the free time you actually have. It writes the plan back to your calendar so your phone reminds you, and it can spot assignments and forms in your email.

Open it in any browser, or add it to your phone's home screen (Safari: Share → Add to Home Screen).

## How it works

- Everything runs in your browser. There is no server.
- Your to-dos and settings are saved in a private app folder in your own Google Drive, so they follow you between your phone and laptop.
- Calendars count as busy time. Calendars subscribed from Canvas or Schoology (their iCal links) become to-dos with due dates.
- Homework blocks go on your main Google Calendar as "hw · …" events with a 5-minute reminder. home base only ever deletes events it made.

## Setup (for whoever hosts it)

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project.
2. Enable the Google Calendar API, Gmail API and Google Drive API.
3. Set up the OAuth consent screen as External, in Testing, and add each person who will use it as a test user (up to 100).
4. Create an OAuth client ID of type Web application, with this site's address (for example `https://bagleycelia-ctrl.github.io`) under Authorized JavaScript origins.
5. Put the client ID in `config.js`.
