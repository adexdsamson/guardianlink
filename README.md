# GuardianLink

Passive, always-on scam protection. Detection runs on-device first; the cloud only sees redacted clues. Family gets alerted for the dangerous ones.

See [docs/BUILD_PLAN.md](docs/BUILD_PLAN.md) for architecture and schedule.

| Folder | Contents |
|---|---|
| `extension/` | Chrome extension (content script, offscreen inference, overlay) |
| `android/` | Android app (notification listener, overlay Activity, Nano) |
| `shared/` | Tier 1 rules engine (TS), redaction, schemas, eval set |
| `dashboard/` | Caregiver dashboard (Firebase Hosting) |
| `firebase/` | Rules, Remote Config defaults, App Check notes |

License: Apache-2.0
