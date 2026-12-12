# Test results

Release 1.0.0 was tested on 2026-12-12 using Playwright, Chromium 156 for the application, and Chrome for Testing 159 for the unpacked Manifest V3 extension. The final application suite passed 15 test groups. The extension suite passed 5 test groups. Service responses in these suites were synthetic and intercepted. No company account, private fixture, API key, deployment target or legacy dataset was supplied.

## Browser suite

| Group | Observed result |
| --- | --- |
| Startup and language | Georgian landing screen rendered. The English toggle changed the interface. |
| Settings layout | Save remained visible across effective viewport sizes derived from 1366 × 768, 1920 × 1080 and 1024 × 600 at 80%, 100% and 125%. These were emulated viewport dimensions. |
| Navigation and small screen | Light theme, sidebar collapse and the 390 × 690 composer were usable. |
| Arithmetic and history | Operator precedence, invalid division handling and chat persistence across reload passed. |
| Runbook retrieval and import | Imported HTML remained inert. KEEPZ deposit excluded withdrawal, another platform did not inherit a procedure, an unknown provider did not inherit KEEPZ, and RDS CPU and Kafka retrieved relevant sources. |
| Office files and retrieval worker | Extracted DOCX text and XLSX shared strings/numeric cells. A worker ranked 2,880 synthetic headings and returned the requested top five. |
| Handover and Jira | A SetantaBet resolution and Aviator follow-up remained separated. A Jira draft preserved ticket digits and the time reference. |
| Provider discovery | Both model listing requests used the expected path and credential header. |
| Retry and fallback | Gemini 503 was retried. Authorized Groq returned the response. Secret redaction, inert model output and unknown-citation labeling passed. Local requests performed no provider fetch. |
| Provider isolation | Private Runbooks and operational evidence stayed out of the external JSON by default. A Gemini safety stop prevented fallback. |
| Vision transfer | PNG preview and re-encoded WebP payload passed. A rejected Gemini vision request did not send the screenshot to Groq. |
| Provider failures and cancellation | Checked 401, 403, 404, 429, malformed JSON, empty and truncated responses, network deadline and explicit cancellation. Missing credentials produced a local error. |
| Local tools | Compared two numeric windows, opened a Runbook exercise and built a postmortem draft. |
| Vault and backups | Downloaded an encrypted file, rejected a wrong password, restored with the right password, encrypted IndexedDB and unlocked the vault. |
| Schema and disconnected bridge | Rejected an unsupported schema, surfaced the unavailable bridge and finished without uncaught browser-page errors. |

## Extension suite

| Group | Observed result |
| --- | --- |
| MV3 and message origin | Chrome loaded the real unpacked extension. The approved GitHub Pages test URL exchanged a correlated message. Foreign URL paths and origins were rejected. |
| Request authorization | Rejected another platform, unsupported SQL operation, injected extra SQL parameter and excessive metric range. |
| Read-only connections | Checked both health shapes against fixtures. Restricted Grafana results to approved folders and PagerDuty rows to approved service IDs. |
| Saved-target execution | Rejected unapproved targets, unapproved datasources, dynamic Prometheus variables, non-Prometheus targets, a wrong live datasource type and a changed fingerprint. The authorized POST included only the reconstructed saved query and projected numeric samples. |
| Options and status | Opened the actual extension configuration page and verified its ID, declared permissions and paused-monitoring status. |

The test harness used actual Chromium browser and extension messaging with synthetic upstream HTTP bodies. It did not exercise enterprise host permission dialogs, live web authentication, real dashboard formats or Chrome alarm reliability under system sleep.

## Release validation and findings

- JavaScript syntax was checked for the assembled app, the extension worker and the options page.
- The deployment YAML was parsed and inspected for branch triggers, permissions, artifact naming and job ordering. The deployment workflow was not run against a GitHub repository.
- Archive contents, file identities, embedded script CSP hash and SHA-256 checksums were verified.
- An early handover test exposed rounding at the upper time boundary. The default time range now includes the current minute and the regression passed. The installed Chromium did not load the unpacked extension in the test harness. The extension suite passed in Chrome for Testing.

## Scope and outstanding verification

- Gemini and Groq were tested with their API request shapes and synthetic responses. Live API keys, CORS behavior on a company device, real Georgian model quality, quota behavior and specific vision model compatibility remain unverified.
- Grafana and PagerDuty use a read-only bridge. Live company permissions, SSO/VPN behavior, Grafana version-specific APIs and enterprise installation policy remain unverified. The bridge supports approved static Prometheus targets, Grafana metadata and PagerDuty service-scoped incidents. It omits arbitrary SQL, CloudWatch, ClickHouse, Loki queries and write integrations.
- The implementation provides local lexical and concept-based RAG, citations, bounded AI workflows with optional independent review, and operator-directed operational evidence. It does not include neural embeddings, full autonomous tool planning, a service dependency graph, OCR/PDF extraction, API streaming, full structured-output evaluation, or a validated automatic business-impact/recovery engine.
- Coverage is partial for provider intelligence, incident correlation, alert-to-runbook mapping, advanced historical trend analysis, Aviator spreadsheet reporting, editor revision history, and notification delivery. The local alternatives are incident memory, manual evidence attachment, runbook search, numeric comparisons, a basic Aviator report, and shift tasks with in-app due status.
- The only uploaded material was the specification. No existing app, extension or data schema was available to inspect or migrate. The workspace merges its own validated backup format and preserves existing records by ID.
- The application is intended for supervised use. Complete production acceptance against an authorized environment before relying on operational results.
