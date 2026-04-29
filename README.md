# MAECAS: Multi-Agent Earnings Call Analysis System

MAECAS is a local web application for analyzing company earnings call transcripts. It takes a Refinitiv StreetEvents XML transcript as input, runs a multi-agent analysis pipeline, optionally enriches the result with LSEG market data, and produces an investment-focused dashboard called the Earnings Intelligence Console.

The application is designed for finance students, analysts, and instructors who want a structured first pass over a long earnings call. It does not replace professional judgment. It helps the user identify the most important financial signals, management-language changes, risks, catalysts, and evidence to review.

## What MAECAS Produces

The dashboard summarizes:

- Final investment posture: Buy, Monitor, or Avoid.
- Bull case, bear case, key driver, and key risk.
- Primary and secondary investment signals.
- Actual results versus LSEG consensus estimates where available.
- Management tone, hedging, and evasive Q&A behavior.
- Quarter-over-quarter topic and language changes.
- Forward-looking guidance, catalysts, and invalidation triggers.
- Transcript evidence, source tags, and methodology explanations.

## Technology Stack

| Layer | Technology | Role |
|---|---|---|
| Backend | Python, FastAPI, LangGraph, SQLite | Runs the API, coordinates agents, stores analysis results, and serves dashboard data. |
| Frontend | React, Vite, TypeScript, Tailwind CSS, Recharts | Provides the upload page, progress screen, dashboard panels, and visual charts. |
| LLM layer | Anthropic Claude and/or Google Gemini | Interprets transcript language, risks, guidance, catalysts, and investment signals. |
| Market data | LSEG Data Library for Python | Retrieves price history, fundamentals, consensus estimates, and beat/miss context. |
| Input data | Refinitiv StreetEvents XML | Supplies company metadata, prepared remarks, Q&A, and prior-quarter comparison text. |

## Analysis Pipeline

| Step / Agent | Main input | Main output |
|---|---|---|
| Transcript Parser | Current and optional prior XML transcripts | Company metadata, speaker turns, presentation remarks, Q&A, and transcript citations. |
| Sentiment Agent | Presentation and Q&A text | Tone score, hedging score, evasion index, analyst concerns, and quoted evidence. |
| Financials Agent | Transcript text | Stated financial figures, guidance ranges, and low-confidence flags. |
| LSEG Fetch and Market Context | Ticker/RIC, event date, financials | Price data, consensus estimates, surprise metrics, beat/miss flags, and market context. |
| Expectation vs Reality Agent | Transcript, financials, LSEG data | What changed versus market expectations and whether the change is minor, material, or an inflection. |
| Guidance Agent | Transcript and market context | Forward-looking guidance, catalysts, timing, expected impact, and invalidation triggers. |
| QoQ Delta Agent | Current and prior transcripts | Newly mentioned, repeated, and de-emphasized topics plus hedging and certainty drift. |
| Alpha Signal Agent | All upstream analysis | Buy/Monitor/Avoid posture, bull and bear signals, key driver, key risk, and thesis summary. |
| Orchestrator | All agent outputs | Final dashboard report, methodology entries, warnings, hidden gems, and potential risks. |

## Prerequisites

| Requirement | Needed for | Notes |
|---|---|---|
| Python | Backend server and agent pipeline | Use the backend virtual environment to install Python dependencies. |
| Node.js and npm | Frontend dashboard | Used to run the React/Vite development server. |
| Refinitiv StreetEvents XML transcript | Main input | One current-quarter XML transcript is required. Up to three prior-quarter XML files are optional. |
| LLM API key | AI analysis | At least one supported provider key is needed: Anthropic Claude or Google Gemini. |
| LSEG credentials | Market-data panels | Optional, but needed for consensus, price data, surprise metrics, and beat/miss flags. |
| LSEG Workspace | Desktop LSEG mode only | Required only when using `LSEG_SESSION_TYPE=desktop`. |

## Environment Setup

Create a `.env` file in the `maecas` project directory. This is the same directory from which the backend command `uvicorn backend.main:app ...` is run.

```env
# LLM provider credentials
ANTHROPIC_API_KEY=your-anthropic-api-key
GOOGLE_API_KEY=your-google-api-key

# Optional defaults if prompt YAML omits provider/model
LLM_DEFAULT_PROVIDER=anthropic
LLM_DEFAULT_MODEL=

# LSEG mode: "platform" for LSEG cloud or "desktop" for LSEG Workspace
LSEG_SESSION_TYPE=platform

# Local application settings
LOG_LEVEL=INFO
DATABASE_URL=sqlite+aiosqlite:///./maecas.db
CORS_ORIGINS=["http://localhost:5173"]
MAX_UPLOAD_SIZE_MB=10
```

Only one LLM provider key is required if all configured agents use the same provider. If prompts use both Anthropic and Google, provide both keys.

## LSEG Market Data Setup

LSEG is optional. Without it, MAECAS still runs transcript-based analysis, but market-data panels such as price charts, consensus comparisons, SUE, and beat/miss flags will be limited.

The app selects the LSEG connection mode from `LSEG_SESSION_TYPE` in `.env`. The actual LSEG session credentials are stored in `lseg-data.config.json`, which should stay local and should not be committed.

| Mode | `.env` value | Session opened by the backend | When to use |
|---|---|---|---|
| Platform session | `LSEG_SESSION_TYPE=platform` | `platform.ldp` | Connects directly to LSEG cloud. Use this when platform credentials are available and LSEG Workspace is not needed. |
| Desktop session | `LSEG_SESSION_TYPE=desktop` | `desktop.workspace` | Connects through LSEG Workspace running on the same machine. Use this when Workspace is already open locally. |
| No LSEG | Leave credentials unavailable | No usable LSEG session | Transcript analysis still works, but market-data panels are reduced. |

Example `lseg-data.config.json`:

```json
{
  "sessions": {
    "default": "desktop.workspace",
    "platform": {
      "ldp": {
        "app-key": "your-lseg-app-key",
        "username": "your-lseg-machine-id-or-username",
        "password": "your-lseg-password",
        "signon_control": true
      }
    },
    "desktop": {
      "workspace": {
        "app-key": "your-lseg-app-key"
      }
    }
  }
}
```

For Platform mode, set `LSEG_SESSION_TYPE=platform`, confirm the `platform.ldp` block contains the app key, username or machine ID, password, and `signon_control`, then start the backend. The backend calls `ld.open_session(name="platform.ldp")` during startup.

For Desktop mode, open and sign in to LSEG Workspace first, set `LSEG_SESSION_TYPE=desktop`, confirm the `desktop.workspace` block contains the app key, then start the backend. The backend calls `ld.open_session(name="desktop.workspace")` during startup.

After changing `.env` or `lseg-data.config.json`, restart the backend server so the new session setting is loaded.

## Running the Application

### Backend

From the repository root:

```bash
cd maecas/backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cd ..
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Expected result: the FastAPI backend runs locally on port `8000` and opens the configured LSEG session if available.

### Frontend

Open a second terminal:

```bash
cd maecas/frontend
npm install
npm run dev
```

Then open `http://localhost:5173` in a browser.

## Step-by-Step Usage

| Step | User action | Result |
|---|---|---|
| 1 | Start the backend and frontend servers. | MAECAS becomes available locally. |
| 2 | Open `http://localhost:5173`. | The upload page appears. |
| 3 | Upload the current-quarter Refinitiv XML transcript. | The main earnings call is selected for analysis. |
| 4 | Optionally upload up to three prior-quarter XML transcripts. | Quarter-over-quarter comparison is enabled. |
| 5 | Click Analyze Transcript and wait for pipeline progress. | Agents parse, compare, and synthesize the call. |
| 6 | Review the dashboard from the Decision panel downward. | The user sees the thesis, evidence, market context, language analysis, and forward view. |
| 7 | Check Method buttons and transcript citations. | The user can verify how conclusions were produced. |

## How to Read the Dashboard

Read the dashboard from top to bottom. The top panels provide the investment conclusion, while the lower panels provide evidence, market context, language analysis, prior-quarter comparison, and forward-looking guidance.

- Decision panel: final posture, one-sentence thesis, bull case, bear case, key driver, key risk, and what would change the view.
- Summary panel: primary and secondary signals, highlights, under-discussed threads, and potential risks.
- Market Data / LSEG panel: actual or stated results versus LSEG consensus estimates, surprise metrics, SUE, and beat/miss context.
- Language / Sentiment panel: management tone, hedging, evasion, analyst concerns, and quoted evidence.
- Comparison / QoQ panel: topics that are newly mentioned, repeated, or no longer emphasized compared with prior calls.
- Forward View / Guidance panel: catalysts, timing, expected impact, implicit signals, and invalidation triggers.
- Method buttons and source tags: explanations of inputs, calculations, model prompts, caveats, and whether an item comes from Transcript, LSEG, or Synthesis.

## LLM Configuration

Each agent prompt file in `backend/prompts/agent_*.yaml` can specify its provider and model:

```yaml
provider: anthropic
model: claude-sonnet-4-6
```

or:

```yaml
provider: google
model: gemini-3-flash-preview
```

If a prompt omits a provider or model, the backend can fall back to `LLM_DEFAULT_PROVIDER` and `LLM_DEFAULT_MODEL` from `.env`.

## Troubleshooting

- If upload fails, confirm the file extension is `.xml`.
- If LLM analysis fails, confirm the relevant `ANTHROPIC_API_KEY` or `GOOGLE_API_KEY` is present in `.env`.
- If market data is missing, check `LSEG_SESSION_TYPE`, `lseg-data.config.json`, and whether the backend was restarted after config changes.
- If Platform mode reports a session quota error, close previous platform sessions or keep `signon_control` enabled in `lseg-data.config.json`.
- If Desktop mode fails, confirm LSEG Workspace is open and signed in before starting the backend.
- If QoQ comparison is missing, confirm that prior-quarter XML files were uploaded.
- If the backend is unreachable, confirm `uvicorn` is running on port `8000`.
- If the frontend page is unreachable, confirm `npm run dev` is running and open `http://localhost:5173`.

## Security Notes

Do not commit `.env`, `lseg-data.config.json`, API keys, passwords, or local database files. These files are intended to stay local because they may contain LLM and LSEG credentials.
