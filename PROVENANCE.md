# Sources for the privacy notice

Checked 26 December 2026. Recheck each figure against its primary source when the policy changes. Start with the notice in index.html, then align delete-account.html and the English consent strings in constants/consentText.ts. Comparing those strings with one another only tests consistency.

## Anthropic API

The standard period is up to 30 days. Different service settings, agreements, legal obligations and safety enforcement can affect retention. For content flagged as violating the usage policy, the published limits include up to two years for inputs and outputs and seven years for safety classification scores. No zero-retention agreement is assumed. The earlier, unsupported seven-day statement was corrected on 9 August 2026.

- [Commercial API retention and exceptions](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)
- [Data processing locations](https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers)

## Diagnostics and service logs

Google starts removing Crashlytics records after 90 days. Completion can take longer. Render keeps service logs for 7 to 30 days depending on the workspace plan. A web service instance type alone does not establish a workspace plan.

- [Firebase retention by product](https://firebase.google.com/support/privacy)
- [Render log retention](https://render.com/docs/logging)

## Deen Room data flows

The Android v7 review covers the account service, cloud sync, data export and removal, billing identity, consent and reporting. The reporting path applies only where enabled. Chat history and cached coordinates can be part of a user export without being part of routine profile sync. Logout, clearing one device, deleting a registered account and cancelling a purchase have different effects.

- Server report handler and cleanup in aiReports.js. Reports carry a 30-day expiry. The job starts at boot and runs at 24-hour intervals while the server is running. It also checks for deleted Firebase identities. Neither expiry nor identity deletion guarantees immediate removal.
- Usage accounting in premiumUsage.js and premium.js. Daily counts and request records use the UTC day start plus two days. The last reservation sets a seven-day expiry for daily spending and a 65-day expiry for monthly spending. Expiry fields are not evidence of an enabled [Firestore TTL policy](https://firebase.google.com/docs/firestore/ttl).
- [Play guidance on account deletion](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en)
- [Play policy for generative AI](https://support.google.com/googleplay/android-developer/answer/13985936)
