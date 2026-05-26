# Touch Calendar

Touch Calendar is a touchscreen-friendly Google Calendar and Google Tasks dashboard for Windows.

It is designed for wall-mounted displays, family calendars, kitchen command centers, and always-on dashboard screens.

---

## Download Version

This README is for the Windows EXE version.

Users do not need to install Python, PyQt6, or any Python dependencies.

The EXE already includes the required app dependencies.

---

## Public Download Folder

Your folder should look like this:

```text
TouchCalendar/
├── calendar_app.exe
├── calendars.json
└── README.md
```

The notification sound is already bundled inside `calendar_app.exe`.

This version does not require a separate `sounds` folder.

---

## Files You Need to Add

Before using the app, each user must create their own Google OAuth credentials file:

```text
credentials.json
```

Place it in the same folder as `calendar_app.exe`.

Final user folder should look like this:

```text
TouchCalendar/
├── calendar_app.exe
├── calendars.json
├── credentials.json
└── README.md
```

---

## Files the App Creates Automatically

After signing in and syncing, the app creates:

```text
token.json
calendar.db
```

Your folder may then look like this:

```text
TouchCalendar/
├── calendar_app.exe
├── calendars.json
├── credentials.json
├── token.json
├── calendar.db
└── README.md
```

---

## Private Files

Do not upload, publish, or share these files:

```text
credentials.json
token.json
calendar.db
```

These files are user-specific.

`credentials.json` belongs to your Google Cloud project.

`token.json` stores your Google sign-in token.

`calendar.db` stores the local app database/cache.

---

## Calendar Configuration

Calendar IDs are configured in:

```text
calendars.json
```

Example:

```json
{
  "calendars": [
    {
      "name": "My Calendar",
      "calendar_id": "primary",
      "color_name": "Blue",
      "card_color": "#2e86de"
    },
    {
      "name": "Shared Calendar",
      "calendar_id": "PASTE_SHARED_CALENDAR_ID_HERE",
      "color_name": "Green",
      "card_color": "#0b8043"
    }
  ]
}
```

Use this for your main Google Calendar:

```text
primary
```

`primary` means the main calendar of the Google account you sign into.

For shared calendars, replace:

```text
PASTE_SHARED_CALENDAR_ID_HERE
```

with the real shared calendar ID.

The app ignores the placeholder until it is replaced.

---

## How to Find a Google Calendar ID

1. Open Google Calendar:
   https://calendar.google.com/

2. Click the gear icon.

3. Open **Settings**.

4. Select the calendar from the left side.

5. Scroll to **Integrate calendar**.

6. Copy the **Calendar ID**.

7. Paste it into `calendars.json`.

Calendar IDs may look like:

```text
example@gmail.com
```

or:

```text
abc123example@group.calendar.google.com
```

---

## Google APIs Required

Touch Calendar needs these Google APIs enabled:

```text
Google Calendar API
Google Tasks API
```

Helpful links:

```text
Google Cloud Console
https://console.cloud.google.com/

APIs & Services Dashboard
https://console.cloud.google.com/apis/dashboard

API Library
https://console.cloud.google.com/apis/library

Google Calendar API
https://console.cloud.google.com/apis/library/calendar-json.googleapis.com

Google Tasks API
https://console.cloud.google.com/apis/library/tasks.googleapis.com

Google Auth Platform
https://console.cloud.google.com/auth/overview

OAuth Clients
https://console.cloud.google.com/auth/clients

Test Users / Audience
https://console.cloud.google.com/auth/audience
```

Enable both APIs in the same Google Cloud project that you use to create `credentials.json`.

---

## Create Google OAuth Credentials

1. Go to Google Cloud Console:
   https://console.cloud.google.com/

2. Create a new project, or select an existing project.

3. Open the API Library:
   https://console.cloud.google.com/apis/library

4. Enable:
   - Google Calendar API
   - Google Tasks API

5. Open Google Auth Platform:
   https://console.cloud.google.com/auth/overview

6. Configure the app name, support email, and audience.

7. If the app is in testing mode, add your Gmail account as a test user:
   https://console.cloud.google.com/auth/audience

8. Open OAuth Clients:
   https://console.cloud.google.com/auth/clients

9. Create an OAuth Client ID.

10. Select:

```text
Desktop app
```

11. Download the JSON file.

12. Rename it to:

```text
credentials.json
```

13. Place it beside:

```text
calendar_app.exe
```

---

## First Run

1. Extract the Touch Calendar ZIP.

2. Edit `calendars.json`.

3. Add your own `credentials.json`.

4. Double-click:

```text
calendar_app.exe
```

5. Click **Sync Google**.

6. A browser window will open.

7. Sign into your Google account.

8. Approve access to Google Calendar and Google Tasks.

9. Return to the app.

The app will create `token.json` and `calendar.db`.

---

## Google Permission Scopes

Touch Calendar uses these Google permission scopes:

```text
https://www.googleapis.com/auth/calendar.readonly
https://www.googleapis.com/auth/tasks
```

Calendar access is read-only.

Tasks access allows the app to show tasks and mark tasks complete.

---

## Notification Sound

The notification sound is bundled inside:

```text
calendar_app.exe
```

Users do not need to add a sound file.

Custom user sounds are not supported in this EXE build.

---

## Troubleshooting

### Missing credentials.json

Make sure `credentials.json` is in the same folder as `calendar_app.exe`.

---

### invalid_scope

This usually means the required APIs were not enabled, or the token was created before scopes changed.

Fix:

1. Enable Google Calendar API.
2. Enable Google Tasks API.
3. Delete `token.json`.
4. Open the app again.
5. Click **Sync Google**.
6. Sign in again.

---

### disabled_client

This means the Google OAuth client was disabled.

Fix:

1. Create a new OAuth Desktop App client.
2. Download the new JSON file.
3. Rename it to `credentials.json`.
4. Replace the old `credentials.json`.
5. Delete `token.json`.
6. Sign in again.

---

### Calendar not showing

Check these items:

1. The calendar ID in `calendars.json` is correct.
2. The Google account you signed into has access to that calendar.
3. Shared calendars are shared with the signed-in Google account.
4. The placeholder `PASTE_SHARED_CALENDAR_ID_HERE` has been replaced.

---

### Windows warning when opening the EXE

Windows may show a warning for unsigned apps.

This is common for small or new apps.

To reduce warnings, the app publisher can code-sign the EXE with a trusted code-signing certificate.

---

## Public Release Notes

For public releases, include:

```text
calendar_app.exe
calendars.json
README.md
```

Do not include:

```text
credentials.json
token.json
calendar.db
```
