# Third-party figures in the policy — where they come from

The policy hardcodes three retention figures that are OUTSIDE our
control. This file records the source and verification date for each,
so a future audit can RE-VERIFY instead of re-deriving. Background:
the policy (and the in-app consent text) stated "up to 7 days" for
Anthropic from 2026-08-07 to 2026-08-09 — a figure whose source nobody
could trace, and which turned out to be wrong. That is the failure
class this file exists to prevent.

Rule: when a policy version is bumped, every figure below is
re-checked against its source, and the "verified" date is updated —
even when the figure is unchanged.

## 30 days — Anthropic (sections 4.1 and 6)

Anthropic deletes API inputs and outputs within 30 days; requests
flagged under their usage policy can be retained longer under their
safety terms. ZDR (zero data retention) requires a separate commercial
agreement, which Hikma does NOT have — the standard terms apply.

- Source: https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
  and https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- Verified: 2026-08-09 (this correction replaced the untraceable
  "up to 7 days" claim).

## 90 days — Google Crashlytics (sections 3.3 and 6)

Crash and error reports are retained in the Firebase console for
90 days.

- Source: https://firebase.google.com/docs/crashlytics (data retention)
- Verified: 2026-08-09.

## 7 days — Render service logs (sections 4.1 and 6)

Render's free tier retains service logs (HTTP request metadata and the
app's own stdout/stderr) for 7 days. NOTE: this figure is TIER-BOUND —
if the backend moves off the free tier, paid tiers retain longer, and
the policy must be updated.

- Source: https://render.com/pricing (log retention per plan) and
  https://render.com/docs/logging
- Verified: 2026-08-09.

## Single-source rule

Each figure has ONE authoritative place in our texts: the policy
(index.html). The in-app consent text (constants/consentText.ts in the
app repo) repeats the Anthropic figure because it must stand alone in
front of the user — its comment points HERE. Correct the policy first,
then the consent text, never the other way around. Two texts that
merely repeat each other confirm each other; they do not check each
other.
