# Date Scheduler

A playful, romantic web app for asking someone out and planning the date. The visitor picks a day and time, chooses activities, and confirms. The app then creates a Google Calendar event and emails an invite to both people.

## How It Works

1. **Landing page**: a heart-rain animation and a rotating compliment. The "Not interested!" button cycles through increasingly cheeky messages until the only button left is "Let's go!".
2. **Pick a date and time**: choose a day from a calendar (past dates are disabled) and a time slot. Slots run 9:00 to 17:00 in 30-minute steps, and Fridays end earlier (14:00).
3. **Pick activities**: select any number of activity cards (coffee, movie night, dinner, picnic, arcade and more).
4. **Confirm**: a summary dialog shows the plan. Confirming sends it to the backend.
5. **Calendar invite**: the backend creates an event in Google Calendar with the chosen activities in the description, email and popup reminders, and invites for both attendees.
6. **Confirmation page**: a success message and a fun GIF.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (static export), React 19, Chakra UI 3, Material UI, Tailwind CSS 4, `@internationalized/date` |
| Backend | Node.js (ES modules), Express 5, `googleapis`, `cors`, `dotenv` |
| Integration | Google Calendar API with OAuth 2.0 (refresh token) |

## Project Structure

```
date-scheduler/
├── backend/
│   ├── server.js          # POST /api/schedule: builds the event and inserts it into Google Calendar
│   ├── refreshToken.js    # One-off helper that runs the OAuth flow and prints a refresh token
│   └── package.json
└── frontend/
    ├── app/
    │   ├── page.tsx                       # Landing page
    │   ├── scheduler/
    │   │   ├── page.jsx                   # Date/time picker and activity step (two-panel slider)
    │   │   ├── dateActivities.jsx         # Activity cards
    │   │   └── confirmDateDialog.jsx      # Summary dialog and API call
    │   ├── confirmation/page.jsx          # Success page
    │   └── hearts-animation/              # Falling-hearts animation
    ├── components/ui/                     # Chakra provider, toaster, tooltip, color mode
    └── public/                            # Images, including the confirmation GIF
```

## Getting Started

### Prerequisites

- Node.js (a recent LTS release) and npm
- A Google Cloud project with the **Google Calendar API** enabled and an OAuth client ID (Desktop app type)

### 1. Get Google credentials and a refresh token

1. In the [Google Cloud Console](https://console.cloud.google.com/), enable the Calendar API and create an OAuth client ID (Desktop app).
2. Download the client JSON and save it as `backend/credentials.json`. It is already git-ignored.
3. Install dependencies and run the helper:

```bash
cd backend
npm install
node refreshToken.js
```

4. Sign in with the Google account whose calendar should own the events. The refresh token is printed to the terminal. Copy it into your `.env` as `GOOGLE_REFRESH_TOKEN`.

> If your OAuth consent screen is in "Testing" mode, Google expires refresh tokens after 7 days. Publish the app, or regenerate the token when invites stop working.

### 2. Configure and run the backend

Create `backend/.env`:

```env
PORT=4000
GOOGLE_CLIENT_ID="<from credentials.json>"
GOOGLE_CLIENT_SECRET="<from credentials.json>"
GOOGLE_REDIRECT_URI="<a redirect URI from your OAuth client, e.g. http://localhost>"
GOOGLE_REFRESH_TOKEN="<from refreshToken.js>"
```

There is no `start` script yet, so run the server with:

```bash
node server.js
# or, for auto-reload
npx nodemon server.js
```

### 3. Configure and run the frontend

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL="http://localhost:4000"
```

Then:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## API

### `POST /api/schedule`

Creates the calendar event.

```jsonc
{
  "date": [{ "year": 2026, "month": 12, "day": 12 }],  // array from the Chakra DatePicker
  "time": { "hour": 14, "minute": 30 },
  "timezone": "America/New_York",                       // the visitor's browser timezone
  "activities": ["Coffee Run", "Park Walk"]
}
```

**Success:** `{ "status": "success", "eventLink": "<Google Calendar URL>" }`
**Failure:** HTTP 500 with `{ "status": "error", "message": "..." }`

## Customizing

Several personal details live directly in the code. Change them for your own use:

| What | Where |
| --- | --- |
| Event title, location and the two attendee emails | `backend/server.js` (the `event` object) |
| Reminder timing (email 24 hours before, popup 10 minutes before) | `backend/server.js` |
| Names, greeting text and the rotating messages | `frontend/app/page.tsx`, `frontend/app/layout.tsx`, `frontend/app/confirmation/page.jsx` |
| Activity list (name, description, duration, image) | `frontend/app/scheduler/dateActivities.jsx` |
| Time slot hours | `generateTimeSlots` in `frontend/app/scheduler/page.jsx` |
| Confirmation GIF | `frontend/public/saiki.gif` |

## Deployment Notes

- The frontend is configured for static export (`output: "export"`), so `npm run build` produces a folder you can host on any static host.
- The backend must be deployed separately (for example on any Node host). Set the same environment variables there and point `NEXT_PUBLIC_API_URL` at its URL when building the frontend.

## Known Limitations

- **Simulated availability:** unavailable time slots are generated from the date, not read from a real calendar, so busy times are not respected.
- **Event end time:** every event ends at 11:59 PM on the chosen day rather than after the selected activities.
- **No validation or rate limiting:** the endpoint accepts any request, and CORS is open to all origins. Anyone who can reach the backend URL can create events on the connected calendar, so restrict the origin or add a simple shared secret before publishing it.
- **Errors are silent in the UI:** if scheduling fails, the error is only logged to the browser console.
