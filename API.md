# Xgo Road Trip Companion — API

API-ready — works offline as a demo now, connect your own API key to go live. No keys are included. Never put a real key in code or in chat.

## Correct APIs

### OSRM Routing API (route + distance, free, no key)
- **Base URL:** `https://router.project-osrm.org/route/v1/driving/`
- **Auth:** None — public demo server
- **Key / token:** `None needed`

### Open-Meteo Weather API (free, no key)
- **Base URL:** `https://api.open-meteo.com/v1/forecast`
- **Auth:** None — public API
- **Key / token:** `None needed`

### OpenStreetMap Nominatim (place lookup, free, no key)
- **Base URL:** `https://nominatim.openstreetmap.org/search`
- **Auth:** None — public API, follow usage policy
- **Key / token:** `None needed`

## What you need to supply to go live

- Your own account for that service, your own API key / OAuth token, entered only in your own terminal or config (never in chat, never in code).
- Follow that service's rules and rate limits.

## Honest limits

Demo route and tones are made up. A live version can use OSRM for real routes, Open-Meteo for real weather, and Nominatim for real places — all free, no key. Never use a phone while driving — passenger only, or before/after driving.

## Google Gemini

**Version: 1.3.2** • Gemini API readiness — your own key, your own account.

## What Gemini is

Google Gemini is Google's family of AI models. The example model used here
is `gemini-3.8-flash`: it understands text and images (multimodal), handles
long documents, and answers fast. You do **not** get a Gemini account or key
with this product — you bring your own, free from Google AI Studio.

### Gemini 3 models (Dec 2026)

- **Gemini 3.8 Flash (default)** — `gemini-3.8-flash`: 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input. Pricing: $0.75/$3.75 per 1M tokens (input/output) intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Gemini 3 Pro (pro option)** — `gemini-3-pro`: $1.25/$5.00 per 1M tokens, 2M-token context for paid customers.
- **Gemini 3 Flash Preview** — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

## The correct Gemini API

- **Base URL:** `https://generativelanguage.googleapis.com/v1beta`
- **Example model:** `gemini-3.8-flash`
- **Pro option:** `gemini-3-pro` (Gemini 3 Pro — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers)
- **Generate endpoint:** `POST /v1beta/models/gemini-3.8-flash:generateContent`
- **Full URL:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent`
- **API key:** get your own at Google AI Studio (https://aistudio.google.com).
  Set it as the environment variable `GEMINI_API_KEY` on your own machine or
  server. **Never** put a real key in a file you share, in code, or in chat.
  This product ships with an **empty placeholder only** — no real key is
  included, and no key was ever invented for it.

## Example request (your own key, your own machine)

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents": [{"parts": [{"text": "Say hello in one sentence."}]}]}'
```

Or with the key in a config file, the shape this product uses is:

```json
{
  "gemini": {
    "api_key": "",
    "model": "gemini-3.8-flash",

    "pro_model": "gemini-3-pro",
    "endpoint": "https://generativelanguage.googleapis.com/v1beta"
  }
}
```

Fill in `api_key` only in **your own private copy** (`config.json`, never the
shipped `config.example.json`), and prefer the `GEMINI_API_KEY` environment
variable where you can.

## What this product does with Gemini

Optional upgrade: ask Gemini to draft a trip summary or a packing checklist from the demo route before you leave. Gemini does not provide live routes, traffic, or road conditions — the companion is still a demo, and you must check real road conditions before you go.

## Setup

1. Go to Google AI Studio and create your own API key.
2. Keep the key private. On your own machine: `export GEMINI_API_KEY="your-key"`.
3. If a config file is used, copy `config.example.json` to `config.json` and
   fill in the `gemini` block there — never edit the example file with a real key.
4. Calls to Gemini need internet. Without a key (or without internet) this
   product still works as documented in its README — the Gemini part is optional.

## Honest limits

- This product does **not** beat Gemini on raw capability, model size, or
  scale. Gemini is Google's model; this starter simply gives you a simple,
  honest way to use it.
- Gemini needs internet, your own key, and Google's usage terms, which may
  include charges. Check Google's pricing and terms before heavy use.
- Gemini can get things wrong, invent details, or misunderstand a request.
  Check its answers before sending them to customers or acting on them.
- What Xgo offers instead is simple and honest: a one-off price, no
  subscription, no account needed to use the product itself, and a starter
  made to help people — not a claim to out-perform Google.
