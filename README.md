# CampusFlow Backend

This backend handles announcement ingestion, deadline extraction, Google Calendar event creation, and WhatsApp reminder sending.

## Setup

1. Copy `.env.example` to `backend/.env`.
2. Fill `backend/.env` with your keys:
   - `OPENAI_API_KEY`
   - `TWILIO_ACCOUNT_SID`
   - `TWILIO_AUTH_TOKEN`
   - `TWILIO_WHATSAPP_FROM`
   - `GOOGLE_CALENDAR_ID`
   - `GOOGLE_SERVICE_ACCOUNT_KEY`
   - `N8N_WEBHOOK_URL`
   - `PORT=4000`
3. Install dependencies from the repo root:
   - `npm run install-all`
4. Start the backend:
   - `npm run dev --workspace backend`

## API

POST `/api/ingest`

Request body:
- `text`: string announcement text or chat message
- `studentPhone`: WhatsApp phone number in E.164 format, e.g. `+919876543210`
- `reminderMinutes` (optional): minutes before due time to send reminders

Response:
- `deadlines`: array of processed deadlines with `eventId` and message metadata
