# GuardianLink: build plan v2 (passive, always-on protection)

**Deadline:** Nov 30, 2026, 2:00 PM PT. Aim to submit by **10:00 AM PT**.
**Pitch:** GuardianLink watches incoming messages and the websites you open, *without you doing anything*. When something looks like a scam, a warning appears **on top of the app you're using**. The check runs privately on your device; the cloud only sees redacted clues. Family gets alerted for the dangerous ones.

The "paste a message" screen from v1 is now only a fallback. The product is **zero-effort detection plus an overlay warning**.

---

## 1. Platform facts that drive the design (verified in docs, 2026-11-27)

| Fact | Source | Consequence |
|---|---|---|
| Android on-device inference only works **when the app is the top foreground app**. Background use, *including a foreground service*, returns `BACKGROUND_USE_BLOCKED`. | ML Kit GenAI docs | A notification listener or accessibility service **can't** call Gemini Nano. The background scan must use rules plus the cloud, and Nano runs once our warning screen is on top. |
| AICore per-app quota: `BUSY` and `PER_APP_BATTERY_USE_QUOTA_EXCEEDED` (a daily-type quota) | ML Kit GenAI docs | Don't send every message to the LLM. A cheap pre-filter decides which ones are worth checking. |
| Android Nano devices: Pixel 9 (Nano 3), Pixel 10/11, Galaxy S25/S26, OnePlus 13/15, others (Nano 4) | ML Kit device list | Check your phone. Without one, Android still works through the redacted-cloud path. |
| Chrome Prompt API is available to **extensions since Chrome 138**, with no flag or origin trial | Chrome docs | The Chrome extension is the most reliable on-device surface. |
| Prompt API is **not available in Web Workers**; only top-level windows and same-origin iframes | Chrome docs | Not available in the extension's service worker. Run inference in an **offscreen document** (verify in the day-1 spike against Google's `ai.gemini-on-device` sample). |
| Chrome Nano hardware: >4 GB VRAM, *or* 16 GB RAM with 4 cores, plus 22 GB free disk; Windows/Mac/Linux | Chrome docs | Check your laptop first. Pre-download the model before recording. |
| On-device languages: Chrome en/es/ja/de/fr; Android en/ko validated | Docs | English demo. The cloud path handles other languages. |
| `response.inferenceSource` returns ON_DEVICE / IN_CLOUD | Firebase AI Logic | 🔒/☁️ badge on every warning. |
| `PREFER_ON_DEVICE` falls back to the cloud **with the raw prompt** | Firebase AI Logic | Raw content goes only to `ONLY_ON_DEVICE`. The cloud only gets redacted indicators. |

## 2. How detection works: the 3-tier pipeline

```
           ┌──────────── CAPTURE (automatic, no user action) ─────────────┐
 Android:  NotificationListenerService  → SMS, WhatsApp, Telegram, Messenger, Gmail text
           AccessibilityService         → current URL in Chrome/Samsung Internet
 Chrome:   content script               → every page URL + visible text/forms
           MutationObserver             → new messages in WhatsApp Web / Gmail / Messenger
           └──────────────────────────────┬───────────────────────────────┘
                                          ▼
 TIER 1 · Rules engine (on-device, no LLM, <5 ms, works in background)
   • URL checks: punycode/homoglyph, lookalike of top brands/banks (edit distance),
     raw IP, URL shorteners, odd TLDs, login/payment form on unknown domain
   • Text signals: urgency, gift cards/crypto/wire, OTP/PIN request, "account suspended",
     impersonation of bank/utility/family ("Hi Mum, new number")
   • Context: sender not in contacts or family allowlist, first-time domain
   • Pattern list + weights come from Remote Config (update live)
   → score 0–100.  Below 30: stop silently (most messages end here)
                                          ▼
 TIER 2 · Cloud deep check  ☁️  (ONLY_IN_CLOUD · background allowed · consented at setup)
   input = REDACTED indicators only: domains, signal codes, amount buckets, sender type
   + URL context / Search grounding on the domain or number
   → verdict + known-pattern name
                                          ▼
 TIER 3 · Private explanation  🔒  (ONLY_ON_DEVICE, Gemini Nano)
   runs on the FULL raw message, but only once our warning UI is on top
   (Android: the warning Activity is the top app → Nano is allowed)
   → structured JSON: risk, reasons, plain-language explanation, what-to-do
```

**Decision rule (quality gate):**
- **Red full warning:** Tier 1 ≥ 70 **and** Tier 2 agrees, *or* a hard rule hit (known-bad domain or OTP request from an unknown sender).
- **Amber bubble:** a single tier says suspicious.
- **Nothing:** everything else.

A red warning needs **two independent tiers to agree**. That's the main defense against false alarms.

## 3. The overlay: how warnings appear on top of other apps

### Android
- **Permission `SYSTEM_ALERT_WINDOW` ("Display over other apps")** is granted during onboarding.
- **Amber:** a small floating **bubble** pinned to the screen edge ("⚠️ That message looks risky. Tap to check").
- **Red:** launches a **translucent, dialog-style Activity** directly over WhatsApp or Chrome.
  - Apps holding `SYSTEM_ALERT_WINDOW` are exempt from Android's background-activity-start limits, so it can pop up on its own (verify in the day-1 spike).
  - Because that Activity is now the **top foreground app**, Gemini Nano is allowed to run, and Tier 3 produces the private explanation right there.
- **Fallback if the auto-launch is blocked:** a high-priority heads-up notification with a full-screen intent. Tapping it opens the same Activity.
- **Warning card buttons:** **Block & delete guidance** · **Call my family** · **It's safe (from someone I know)** · **Explain more**.

### Chrome extension
- The content script injects a **shadow-DOM overlay** (styles isolated from the page):
  - **Red:** a full-page interstitial *before* the user types into a login or payment form.
  - **Amber:** a banner pinned above a suspicious WhatsApp Web or Gmail message.
- The toolbar icon badge shows the count of warnings today, and `chrome.notifications` alerts for background tabs.
- Inference runs in the **offscreen document**: Firebase AI Logic hybrid model, `ONLY_ON_DEVICE`. Results go back to the content script by message passing.

## 4. Quality checks (built in, not bolted on)

1. **Golden eval set** (`/eval`): ~60 labeled messages (scams from r/Scams patterns plus normal family, bank and delivery texts) and ~30 URLs (real brands, lookalikes, phishing-style). `npm run eval` prints **precision, recall, false-positive rate per tier, on-device vs cloud agreement, and p50/p95 latency**. Put the table in the README; judges reward evidence.
2. **Two-tier agreement** before any red warning (above).
3. **Schema validation:** every LLM output is validated against the JSON schema. If it's invalid or times out, fall back to the Tier 1 + Tier 2 verdict, never to "safe".
4. **Allowlists and dedupe:**
   - Family contacts, the user's frequent senders, and the top 1,000 domains are auto-allowed.
   - The same thread or domain is warned about at most once per 24 hours, so the app never nags.
5. **User feedback loop:** the "It's safe" and "This was a scam" buttons record **metadata only** (signal codes, tier scores) to Firestore. A small admin view shows the false-positive rate. Thresholds are tuned through **Remote Config** with no app update.
6. **Quota-aware:** Tier 1 filters out about 90% of messages, so Nano and cloud calls stay rare. Android `BUSY` errors get exponential backoff.

## 5. Firebase products
- **AI Logic hybrid:** `ONLY_ON_DEVICE` Tier 3 and `ONLY_IN_CLOUD` Tier 2, with `inferenceSource` badges.
- **App Check:** debug provider (accepted for submission). Note in the README: Play Integrity for production, plus an extension App Check plan.
- **Auth:** the caregiver uses Google sign-in; the protected person pairs with a 6-digit code.
- **Firestore:** `families/{id}/alerts` (risk, signals, redacted indicators, tier scores, source, action taken, never raw text), `feedback/{id}`, `pairingCodes/{code}`.
- **Remote Config:** `rule_weights`, `scam_patterns`, `red_threshold`, `amber_threshold`, `allow_domains`.
- **Hosting:** the caregiver dashboard (live alert feed and a "Call" button).

## 6. Scope for 3½ days (be ruthless)

**Must ship:** Chrome extension (passive web plus WhatsApp Web/Gmail) · Android notification listener plus overlay · the 3-tier pipeline · eval script · minimal caregiver dashboard.
**Cut if behind, in this order:** the Android accessibility URL capture → Gmail support → the admin feedback view → the caregiver dashboard polish.

| Day | Chrome extension | Android | Shared |
|---|---|---|---|
| **Fri 27** | **Spike:** Prompt API in the offscreen document through the Firebase SDK; get the content script to offscreen round-trip working | **Spike:** notification listener reads a WhatsApp/SMS text, and the overlay Activity auto-launches and runs Nano in it | Firebase project, App Check debug tokens, Remote Config, Tier 1 rules engine in TypeScript (port to Kotlin), eval set started |
| **Sat 28** | URL plus form detection, the red interstitial, the WhatsApp Web MutationObserver plus amber banner | Bubble plus red Activity UI, Tier 2 cloud call from the listener, Tier 3 in the Activity | Tier 2 redaction plus prompt, Firestore alerts plus rules, pairing |
| **Sun 29** | Polish, badges, dedupe and allowlist | Accessibility URL capture (if time), polish | Caregiver dashboard, `npm run eval` results, README |
| **Mon 30** | — | — | Record the video, YouTube, Devpost text, Apache-2.0 license, **submit by 10 AM PT** |

**Day-1 spikes are go/no-go gates.**
- If the overlay Activity can't run Nano, Android falls back to Tier 1 + Tier 2 plus notification warnings. Nano then runs when the user taps the notification and opens the Activity.
- If the offscreen document can't reach the Prompt API, run inference in the **side panel** instead.

## 7. Demo video (≤ 3:00)
1. **0:00–0:15 Problem:** parents losing savings to WhatsApp and SMS scams, and families who can't read their messages.
2. **0:15–0:55 Android, zero effort:** a scam SMS arrives ("Your gas supply ends 9:30 PM, pay now"), and a red GuardianLink warning **pops over the messaging app automatically**, marked 🔒 on-device. Then a normal text from a grandchild arrives, and nothing happens.
3. **0:55–1:35 Chrome:** open a lookalike bank link, and the red interstitial appears *before* the password field. In WhatsApp Web, an amber banner appears above a "Hi Mum, new number" message.
4. **1:35–2:00 Hybrid proof:** a "what the cloud saw" panel shows only the domain and 3 signal codes. The 🔒/☁️ badges are visible.
5. **2:00–2:25 Family:** the caregiver dashboard lights up live, with a "Call Mom" button.
6. **2:25–2:50 Quality:** the eval table (precision/recall per tier), plus a live Remote Config threshold change.
7. **2:50–3:00** Close.

## 8. Risks
| Risk | Mitigation |
|---|---|
| No Nano-capable Android phone | The Android flow still works through Tier 1 + Tier 2 (☁️ badge). Nano is shown on Chrome. |
| Laptop doesn't meet the Chrome Nano hardware requirements | Borrow a machine or use a cloud desktop with a GPU for the recording. Check on day 1. |
| Play Store policy on AccessibilityService and notification access | The hackathon ships a sideloaded APK. The README notes the policy declarations needed for production. |
| WhatsApp hides notification text (privacy setting) | Use SMS in the demo. The README documents the setting. |
| Over-alerting | The two-tier agreement, allowlists, 24-hour dedupe, and Remote Config thresholds. |
