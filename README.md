# Touch Calendar - Public Config Version

Touch Calendar is a touchscreen-friendly desktop calendar and Google Tasks dashboard.

This version is safe for public download because users configure their own Google calendars in:

```text
calendars.json
```

No personal calendar IDs are hardcoded in the Python code.

## Public ZIP should include

Your public download folder should look like this:

```text
TouchCalendar/
├── calendar_app.exe
├── calendars.json
└── README.md
```

The notification sound is already bundled inside the EXE, so there is no separate `sounds` folder in this version.


Do not include these private files in the public ZIP:

```text
credentials.json
token.json
calendar.db
```


## calendars.json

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

Use `primary` for the main calendar of the Google account that signs into the app.

For shared calendars:

1. Open Google Calendar in a browser.
2. Click the gear icon.
3. Open Settings.
4. Select the shared calendar on the left.
5. Scroll to Integrate calendar.
6. Copy Calendar ID.
7. Paste it into calendars.json.

## Helpful Google setup links

```text
Google Cloud Console
https://console.cloud.google.com/

APIs & Services Dashboard
https://console.cloud.google.com/apis/dashboard

API Library
https://console.cloud.google.com/apis/library

Google Auth Platform
https://console.cloud.google.com/auth/overview

OAuth Clients
https://console.cloud.google.com/auth/clients

Test Users / Audience
https://console.cloud.google.com/auth/audience

Google Calendar
https://calendar.google.com/

Google Tasks
https://tasks.google.com/
```

## Google APIs to enable

Enable both in the same Google Cloud project used for your OAuth Desktop App credentials:

```text
Google Calendar API
https://console.cloud.google.com/apis/library/calendar-json.googleapis.com

Google Tasks API
https://console.cloud.google.com/apis/library/tasks.googleapis.com
```

If Google asks you to choose a project, select the same project where you created `credentials.json`.

## OAuth credentials

Use these links:

```text
Google Auth Platform
https://console.cloud.google.com/auth/overview

OAuth Clients
https://console.cloud.google.com/auth/clients

Test Users / Audience
https://console.cloud.google.com/auth/audience
```

Create:

```text
OAuth Client ID -> Desktop App
```

Download the JSON file, rename it:

```text
credentials.json
```

Place it beside:

```text
calendar_app.exe
```

## Build command

This version bundles the app icon and sound into the EXE.

Use this command:

```powershell
C:\Users\User\AppData\Local\Programs\Python\Python314\Scripts\pyinstaller.exe --onefile --windowed --icon=app.ico --add-data "sounds;sounds" --add-data "app.ico;." calendar_app.py
```

Do not use `--add-data "calendars.json;."` for the public release if you want users to edit `calendars.json` outside the EXE.

After building, copy these files into your public download folder:

```text
calendar_app.exe
calendars.json
README.md
```

