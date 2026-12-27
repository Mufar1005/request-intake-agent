# Request Intake Agent

A small prototype that tracks work requests and flags those needing follow-up.
All data is made up.

## What it does
- Flags requests as Overdue, Due soon, Stuck, On track or Done
- Drafts follow-up messages (nothing is sent)
- Uses Gemini to turn a plain message into a structured request
- Adds it only after approval, with a duplicate warning

## Design
The AI reads messages. Python rules handle flags and checks.

## How to run
1. Open `request_intake_agent.ipynb` in Google Colab.
2. Add your own Gemini API key in Colab Secrets as `GEMINI_API_KEY`.
3. Run the cells from top to bottom.

## What testing found
| Problem | Fix |
|---|---|
| Wrong due date for "Friday" | Gave the model a calendar, added a past-date check |
| Requester read as the team being waited on | Added a separate requester field |

## Limits
Uses a fixed "today" date, a small sample and two AI test messages.
