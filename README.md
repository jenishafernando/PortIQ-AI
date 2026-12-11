# PortIQ AI

AI-powered marine logistics early-warning agent built with n8n.

## What it does
A manager types: "Check the risk for shipment SHP001."
The agent then:
1. Reads shipment details from Google Sheets
2. Checks the 3-day weather forecast (Open-Meteo)
3. Searches for port congestion or strike news (Tavily)
4. Scores the risk: Low, Medium or High
5. Saves the result to Google Sheets
6. Writes a report in Google Docs
7. Creates an email draft in Gmail (never sends automatically)

The manager always makes the final decision. The AI only recommends.

## Tools used
n8n, Google Gemini, Open-Meteo, Tavily, Google Sheets, Google Docs, Gmail

## Risk scoring
- Weather risk (heavy rain or strong wind): +40
- Port disruption news: +40
- ETA within 2 days: +20
- 0-30 Low, 31-60 Medium, 61+ High

## Safety rules
- Never cancels or reroutes shipments
- Flags "Unknown - data missing" instead of guessing
- Creates email drafts only

## How to use
1. Import `PortIQ AI.json` into n8n
2. Create your own credentials (Gemini, Google, Tavily)
3. Create a Google Sheet with Shipments and Risk_Results tabs
4. Open the chat and ask for a shipment risk check

## Future upgrades
- Live vessel tracking API
- Email alerts for failed runs
- Real shipment data
