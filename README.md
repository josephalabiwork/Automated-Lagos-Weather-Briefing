<img width="989" height="422" alt="image" src="https://github.com/user-attachments/assets/6685de5f-89a1-4f43-a6a5-4d8d56c50c90" />
<img width="741" height="1280" alt="WhatsApp Image 2026-11-27 at 20 57 19" src="https://github.com/user-attachments/assets/29d42e9d-4e4c-4e4f-88e1-b21475a9f77f" />


# Automated Lagos Morning Weather Briefing

An n8n workflow that retrieves current and daily forecast data for Lagos, uses an AI Agent to prepare a concise morning weather briefing, and sends the result by email.

## What it does

1. Runs daily at 6:30 AM (Africa/Lagos).
2. Requests current conditions and daily forecast data from the Open-Meteo Forecast API.
3. Extracts temperature, feels-like temperature, humidity, wind speed, weather code, daily maximum/minimum temperatures, and maximum precipitation probability.
4. Passes the structured weather data to an AI Agent to generate a short, professional HTML email.
5. Sends the briefing through Gmail.

## Workflow sequence

`Schedule Trigger → HTTP Request → Edit Fields → AI Agent → Gmail`

The OpenAI Chat Model node is connected to the AI Agent as its language model.

## Tools and technologies

- n8n
- Schedule Trigger
- HTTP Request node
- Open-Meteo Forecast API
- Edit Fields (Set) node
- AI Agent
- OpenAI Chat Model
- Gmail

## Location and schedule

- Forecast location: Lagos, Nigeria
- Coordinates configured in the workflow: latitude `6.5244`, longitude `3.3792`
- Time zone: `Africa/Lagos`
- Scheduled time: 6:30 AM daily

## Setup

1. Import `lagos-weather-briefing-workflow.json` into your n8n instance.
2. Open the Gmail node and connect your own Gmail credential.
3. Replace `YOUR_EMAIL_ADDRESS@example.com` in the Gmail node with the email address where you want to receive the briefing.
4. Open the OpenAI Chat Model node and select your own OpenAI credential/model.
5. Confirm the workflow time zone is set to `Africa/Lagos`.
6. Test the workflow manually, verify the email output, then activate the schedule.

## Notes

- The exported workflow has been sanitized for public sharing: account-specific credential bindings and identifiers were removed, and the recipient address was replaced with a placeholder.
- You must configure your own Gmail and OpenAI credentials after importing.
- The workflow uses the Open-Meteo Forecast API endpoint: `https://api.open-meteo.com/v1/forecast`.
- Weather values are supplied by the API; the AI Agent is instructed not to invent weather information.

## Suggested repository contents

- `README.md`
- `lagos-weather-briefing-workflow.json`
- `screenshots/` (optional: add screenshots of the workflow and a sample email, with private details hidden)

