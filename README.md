# Voice Agent Evaluator

Python harness for testing a healthcare AI receptionist over real phone calls. A Groq-hosted LLM plays the patient, Twilio carries the call, and a FastAPI webhook server drives each turn of the conversation. Every call produces a transcript, a recording and a bug report.

## How it works

1. `main.py call` (or `run`) places an outbound call through Twilio.
2. Twilio posts each thing the receptionist says to the FastAPI webhook at `POST /voice`, exposed publicly through ngrok.
3. The server finds the conversation by `CallSid`, adds the turn to its history, and asks the LLM for the patient's next reply.
4. The reply goes back to Twilio as TwiML, which speaks it and waits for the next answer.
5. When the call ends, the transcript is checked against rule-based bug checks (`enums/bug_rules.py`) and saved with the recording and report under `output/`.

See [docs/architecture.md](docs/architecture.md) for the design.

## Stack

- **Python 3**
- **FastAPI** + **Uvicorn**: webhook server (`bot/webhook.py`, `bot/server.py`)
- **Twilio**: outbound calls, speech input, recordings
- **Groq**: LLM for the simulated patient
- **ngrok**: public URL for the webhook

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env
```

Fill in `.env`:

| Variable | Used for |
| --- | --- |
| `GROQ_API_KEY` | LLM replies |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` | Placing calls |
| `TEST_NUMBER` | The number to call |
| `NGROK_AUTH_TOKEN`, `NGROK_BACKUP_ENDPOINT_URL` | Public URL for the `/voice` endpoint |

## Commands

```bash
python main.py validate             # check the Groq API key
python main.py validate --twilio    # also check Twilio and ngrok settings
python main.py simulate --scenario refill   # run a scripted scenario locally, no phone call
python main.py serve [--host 0.0.0.0] [--port 8000]   # start only the FastAPI webhook server
python main.py call                 # place an outbound call (server must already be running)
python main.py run  [--host 0.0.0.0] [--port 8000]    # start the server and place a call
```

Scenarios: `refill`, `appointment`, `insurance`, `urgent`, `angry`.

## Webhook endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `POST` | `/voice` | Receives each speech turn from Twilio, returns TwiML |
| `POST` | `/call-status` | Call status callbacks |
| `POST` | `/recording-status` | Recording ready callbacks |

## Output

```text
output/transcripts/   # conversation transcripts
output/reports/       # bug reports (JSON and Markdown)
output/recordings/    # call recordings
```

## Tests

```bash
python -m unittest discover tests
```
