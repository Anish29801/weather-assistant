# Weather Assistant Agent — Session Summary

> **Date:** 2026-06-17
> **CLI:** agents-cli v0.5.0 | **Python:** 3.12.3 | **ADK:** google-adk >=2.0.0

---

## Project Structure

```
weather-assistant/
├── app/
│   ├── __init__.py              # Exports `app` from agent.py
│   ├── agent.py                 # Root agent definition + tools
│   ├── app_utils/
│   │   ├── telemetry.py         # OpenTelemetry instrumentation
│   │   └── typing.py            # Shared type definitions
│   └── fast_api_app.py          # FastAPI web server entry point
├── tests/                       # Pytest test suite
├── .venv/                       # Virtual environment (uv-managed)
├── .gitignore
├── Dockerfile                   # Container build file
├── GEMINI.md                    # Agent guidance file
├── README.md
├── agents-cli-manifest.yaml     # Project tracker (CLI v0.5.0, ADK template)
├── pyproject.toml               # Dependencies & build config (hatchling)
└── uv.lock
```

---

## Agent Configuration

| Setting | Value |
|---------|-------|
| Project name | `weather-assistant` |
| Template | `adk` (standard ADK agent) |
| Deployment target | `none` (prototype only) |
| Session type | `in_memory` |
| CI/CD | `skip` |
| Region | `us-east1` |

### Auth Mode
- **API Key auth** — Activated when `GEMINI_API_KEY` environment variable is set
- **Vertex AI fallback** — Uses Application Default Credentials (ADC) when no API key is set

### Model
- **`gemini-flash-latest`** via `Gemian()` wrapper
- Retry policy: 3 attempts (`HttpRetryOptions`)

---

## Tools Registered

| Tool | Signature | Description | Behavior |
|------|-----------|-------------|----------|
| `get_weather` | `get_weather(query: str) -> str` | Returns simulated weather for a location | San Francisco → `"60°F and foggy"`; all others → `"90°F and sunny"` |
| `get_current_time` | `get_current_time(query: str) -> str` | Returns current time for a supported city | San Francisco → `America/Los_Angeles` TZ; others → fallback error |

---

## Dependencies

**Runtime:**
- `google-adk[gcp] >= 2.0.0, < 3.0.0`
- `opentelemetry-instrumentation-google-genai >= 0.1.0`
- `gcsfs >= 2024.11.0`
- `google-cloud-logging >= 3.12.0`

**Dev:**
- `pytest >= 9.0.2`, `pytest-asyncio >= 1.0.0`, `nest-asyncio >= 1.6.0`

**Eval (optional):**
- `google-adk[eval] >= 2.0.0`
- `google-cloud-aiplatform[evaluation] >= 1.156.0`

**Lint:**
- `ruff`, `ty`, `codespell`

---

## Test Results

### Query 1 — General Chat
```
$ agents-cli run "How are you?"
→ "I'm doing well, thank you for asking! How can I help you today?"
```
- **Result:** Agent responded naturally and appropriately
- **Tool calls:** None (pure LLM response)

### Query 2 — Weather Tool Call
```
$ agents-cli run "What's the weather in San Francisco?"
→ [tool_call: get_weather({"query": "San Francisco"})]
→ "The weather in San Francisco is currently 60 degrees and foggy."
```
- **Result:** Agent correctly identified the intent, invoked the `get_weather` tool with the right parameter, and formatted the response
- **Tool calls:** `get_weather({"query": "San Francisco"})` ✅

---

## Playground (Web UI)

| Detail | Value |
|--------|-------|
| **URL** | `http://127.0.0.1:8080/dev-ui/?app=app` |
| **Port** | 8080 |
| **Server** | Uvicorn with hot-reload enabled |
| **App selection** | `"app"` from the dropdown |
| **Memory service** | In-memory |
| **Session storage** | Local filesystem (`local_storage.py`) |
| **Status** | HTTP 200 — running and serving requests |

---

## Quick Reference Commands

```bash
# 1. Run a one-off test query
export GEMINI_API_KEY="<your-api-key>"
agents-cli run "What's the weather in Tokyo?"

# 2. Continue a previous session
agents-cli run "Tell me more" --session-id <session-id>

# 3. Start the web playground
agents-cli playground --port 8080

# 4. Run with verbose JSON event logging
agents-cli run "Hello" -v

# 5. Stop the playground server
kill $(ps aux | grep "adk web" | grep -v grep | awk '{print $2}')

# 6. Run tests
uv run pytest

# 7. Lint code
agents-cli lint

# 8. Install dependencies after cloning
agents-cli install
```

---

## Architecture Notes

- The agent runs **entirely in memory** locally — no cloud infrastructure needed
- The `app/__init__.py` entry point exports the `App` object, which the ADK web server discovers automatically
- The `GEMINI_API_KEY` environment variable switches between Gemini API (API key) and Vertex AI (ADC) authentication
- `fast_api_app.py` provides a FastAPI-compatible server for production deployments

---

## Next Steps (Optional)

- [ ] Add real weather API integration (e.g., OpenWeatherMap, WeatherAPI)
- [ ] Add more city timezone support in `get_current_time`
- [ ] Add deployment target via `agents-cli scaffold enhance . --deployment-target cloud_run`
- [ ] Create eval datasets with `agents-cli eval dataset synthesize`
- [ ] Register with Gemini Enterprise via `agents-cli publish gemini-enterprise`
