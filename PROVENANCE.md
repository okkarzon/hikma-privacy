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

## 2026-12-22 review for the draft

This review describes provider documentation. Confirm the settings for the
actual workspace and commercial agreements before the draft goes live.
The prior 2026-08-09 review is in Git history.

### Anthropic API

Standard processing normally removes prompts and responses within 30 days.
Exceptions can include policy enforcement, legal obligations, product features
or contractual changes. Commercial API content is excluded from training by
default. Explicit data sharing, such as feedback, can change that.

- https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
- https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training

### Firebase Crashlytics

The 90 days specify the interval before removal of traces, extracted
minidump information and related identifiers begins. Backup removal takes
additional time.

- https://firebase.google.com/support/privacy

### Render

Use the workspace plan when checking log retention. The service instance
size alone cannot confirm the period. Render lists seven days for Hobby,
14 for Pro and 30 for Scale and Enterprise.

- https://render.com/docs/logging

## Single-source rule

Each figure has ONE authoritative place in our texts: the policy
(index.html). The in-app consent text (constants/consentText.ts in the
app repo) repeats the Anthropic figure because it must stand alone in
front of the user — its comment points HERE. Correct the policy first,
then the consent text, never the other way around. Two texts that
merely repeat each other confirm each other; they do not check each
other.
