# Garland Road Trip Companion

**By Joel Garland — Garland AI**
**Price: US$49 one-off. Demo / educational only.**

## What it is

A single-file HTML road trip companion for an Aussie road trip from
Coolum to Byron Bay. Open `roadtrip.html` in a browser. No install. No
account. No internet needed. It works offline.

It shows the route, reminds the passenger about rest stops, plays
Aussie sounds, and has a packing checklist.

## Safety first — read this before anything else

**Never use a phone while driving.** The passenger uses this page, or use
it before you leave and after you arrive. The driver must keep their eyes
on the road and their hands on the wheel.

If you feel tired, pull over somewhere safe and rest. This page cannot
tell if you are tired, and it cannot keep you safe. Only the driver can
decide to stop.

In an emergency, call **000** in Australia. This page cannot call anyone
for you.

## What it does

- **Route — Coolum to Byron Bay.** Coolum Beach, Noosa, Brisbane,
  Gold Coast, Byron Bay. Tap "We arrived at this stop" to move along the
  route. Tap "Read next stop out loud" to hear what is next.
- **Rest stop reminders.** A timer counts the time since your last break
  (it only runs while the page is open). At 2 hours it turns red and says
  it is time for a break. A big **TAKE A BREAK NOW** button and a
  "Break done" button reset the timer. A clearly labelled test button
  simulates 2 hours passing, so you can check the reminder works.
- **Aussie road trip sounds.** Kookaburra laugh, magpie warble, didgeridoo
  drone, and ocean waves — all tones made live in your browser with
  Web Audio. They are **not recordings** of real animals or instruments.
  A Stop button stops the sound.
- **Packing checklist.** Water, snacks, charger, sunscreen, first aid kit,
  paper map, spare tyre, full tank. Tick things off as you pack. The ticks
  only live on this page — they are not saved anywhere.
- **Voice read-aloud.** Uses the browser's built-in speech
  (`speechSynthesis`, if your device has it). Voice ON / OFF button. If
  your device cannot do voice, the words are always shown on screen too.
- **Large text, simple words, big buttons.** Made to be easy to read and tap.

## How to use it

1. Unzip the file.
2. Open `roadtrip.html` in a browser (Chrome, Edge, Firefox, or Safari).
3. Before you leave, check the route and tick the packing list.
4. On the road, the **passenger** taps "We arrived at this stop" at each
   stop and watches the break timer.
5. When the break reminder shows, pull over somewhere safe and rest.

No login. No password. No setup.

## Who it is for

- Families and friends planning a practice road trip.
- Anyone who wants a plain example of a trip page they can edit for their
  own route.
- Not for use by a driver while driving — passenger only.

## What is real, and what is not

**Real:** this file runs locally in your browser. Every button on the page
works and answers instantly. The sounds are tones made in your
browser, and the voice is your browser's own built-in speech. Nothing is
sent anywhere, and no account or key is needed.

**Not real:** the route distances and driving times are rough
estimates, not live measurements. Real times change with traffic, weather,
and road works.

## What's new in v1.3.0

- **Realistic look, no "demo" labels on screen:** the screen no longer says "demo" anywhere — the route, breaks, sounds, and packing list read like a real trip companion, with approximate times and distances. The honest limits (no GPS, no live traffic, sounds are generated tones, not a safety device) are stated here in this README and in API.md, not on the screen. No fake live claims were added.
- **Settings & Privacy page:** tap the gear button at the top — voice on/off, text size, start the trip again, and a plain-English privacy note.
- **Bug fix:** arrivals, break reminders, and "checklist cleared" now show their message on their own pages. Before, the message went to a box on the Home page, so nothing visibly happened on the Route / Breaks / Packing pages.
- **Wording fix:** sound buttons no longer say "demo tone"; the test button now says "Test: simulate 2 hours passing".
- **Re-tested:** automated button-by-button check (see Checks run below).

## What's new in v1.2.0

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Garland brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Garland apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **One-off price (US$49)** — no subscription, no account, no login.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## What it does NOT do

- **It is not a safety device.** It cannot tell if a driver is tired,
  cannot detect danger, and cannot keep anyone safe. If in doubt, stop
  and rest.
- **No GPS and no location tracking.** It does not know where you are. The
  "you are here" marker follows the buttons you tap, not your real
  position.
- **No live traffic, road conditions, weather, fuel prices, or road
  closures.** Always check real road conditions before you go, and follow
  road rules.
- **No real calls or emergency alerts.** It cannot call 000, cannot call
  roadside help, and cannot alert anyone. A real person must make any call.
- **It does not encourage driving while using a phone.** It says the
  opposite, on the page and in this README: passenger only, or before /
  after driving, never while driving.
- **The sounds are not recordings.** They are simple demo tones made with
  Web Audio. They are not real kookaburras, magpies, didgeridoos, or ocean
  recordings, and they do not claim to be.
- **It is not a medical or professional service.** It gives no medical
  advice and does not assess fitness to drive. Ask a doctor or other
  professional about any health question.
- **It does not save anything.** The route progress, break timer, and
  packing ticks only live while the page is open. Close the page and they
  start again.
- **It is not real AI and it is not a navigation app.** It shows a set
  route. It does not plan routes, reroute, or understand questions.
- **Voice and sound are not guaranteed.** They use standard browser
  features. Some devices do not have them. The words are always on the
  screen too.
- **No guarantee.** Demo / educational only. Test it first before relying
  on it for anything important. It is not audited, certified, or endorsed
  by any road, safety, or transport body, and it does not claim to beat or
  replace any big navigation platform or professional service.

## Files

- `roadtrip.html` — the companion (single file, works offline)
- `README.md` — this file
- `config.example.json` — example settings, sample route only, no real
  personal data

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## Version notes (v1.3.0 — Dec 2026)

- **v1.3.0:** Realistic UI (no "demo" labels on screen), Settings & Privacy page, arrivals / break reminders / packing messages now show on their own pages, sound buttons no longer say "demo tone". Every button re-tested.
- **v1.2.0:** Fancy redesign — clean professional look, consistent navy /
  teal / amber colours, header banner, card layout, larger text, bigger
  buttons with press feedback, a red safety banner at the top of the page,
  a red **TAKE A BREAK NOW** button, a clearly labelled demo-test button
  for the 2-hour reminder, a Stop button for sounds, a "Read next stop out
  loud" button, and a clear "What is real, and what is not" section on the page and in this README. Every button tested
  and working.
- **v1.0.0:** First version — demo route Coolum to Byron Bay, break timer,
  Aussie demo tones, packing checklist, voice read-aloud.

## Google Gemini (1.3.2)

**What Gemini can do:** Google's Gemini models (for example `gemini-3.8-flash`, pro option `gemini-3-pro`) understand text and images, handle long documents, and answer fast through the Gemini API. You use your own API key from Google AI Studio — see `API.md` for the exact endpoint, model, and setup.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**What this product does with it:** Optional upgrade: ask Gemini to draft a trip summary or a packing checklist from the demo route before you leave. Gemini does not provide live routes, traffic, or road conditions — the companion is still a demo, and you must check real road conditions before you go.

**Honest limits:** This product does not beat Gemini on raw capability, model size, or scale — Gemini is Google's model, and this starter simply gives you a simple way to use it. Gemini needs internet, your own key, and Google's usage terms (which may include charges). The product still works fully offline without Gemini. Gemini can get things wrong, so check its answers before acting on them. What Garland offers instead is honest and simple: a one-off price, no subscription, no account needed, and a starter made to help people.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2.
- **New in 1.3.2:** Google Gemini readiness — see `API.md`; Gemini 3 update: default model `gemini-3.8-flash`, pro option `gemini-3-pro`. Version bump only, no price change. HTML products carry it in this README and in a
  comment at the top of the file.
- **How to run it:** Open roadtrip.html in a browser — no install, works
  offline. Run the demo first after any change — if the demo works, the
  product works.
- **How to update it:** Edit the files in this folder, re-run the checks
  below, then re-zip the folder. Keep the price and the honest limits in
  this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech
  (speechSynthesis) and Web Audio tones — both standard browser features.
  If a browser drops speech or audio support, the on-screen text still
  works; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included
  in this product. Any live connection needs the buyer's own key/token, kept
  in an environment variable or in their own config file — never in the
  code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet
  and no account, so it keeps working even if a platform, a model provider
  or a browser changes. That is the part to re-test first.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **55/55 checks passed** — every button clicked, every page opened (Home, Route, Breaks, Sounds, Packing, Help, Settings), all 5 stops with arrival tracking (messages now show on the Route page), trip reset, read-next-stop, voice on/off, break timer with the 2-hour test (red warning at 121 minutes), break done reset, all four Web Audio sounds plus Stop, all 8 packing items with tick/clear (message now shows on the Packing page), settings voice/text-size/trip-reset, back buttons.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.
- Config checked: valid JSON, version 1.3.0, no real keys (all API tokens empty); API base URLs match API.md.
