
---

### `docs/concepts/eta-and-data-freshness.md`
```md
# ETA and data freshness

**Applies to:** Parents/Guardians

ETA accuracy depends heavily on **how recent the tracking data is**.

## Recommended UI signals (best practice)
A user-friendly tracking view should show:
- **Last updated:** e.g., “Updated 2 min ago”
- **Location type:** “Live” vs “Estimated”
- **ETA confidence:** High / Medium / Low (optional)

## What “stale data” means
If the bus location hasn’t updated recently, the app may still show:
- a correct last-known point, but
- an ETA that doesn't reflect current traffic or detours.

## Suggested thresholds (for user communication)
These are example thresholds for explanation text:
- **0–2 minutes:** likely “Live”
- **2–5 minutes:** “Delayed”
- **5+ minutes:** “Stale” (use with caution)

## How to explain this to users (sample copy)
- “Location updated 6 minutes ago. Live updates may be delayed.”
- “ETA may change when the next update is received.”

## Related
- [Troubleshooting: Live Tracking issues](../troubleshooting/live-tracking-issues.md)