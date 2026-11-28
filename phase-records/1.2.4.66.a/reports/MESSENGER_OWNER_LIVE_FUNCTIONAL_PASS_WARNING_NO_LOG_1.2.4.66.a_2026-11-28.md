# Owner live functional PASS and persistent Messenger notice — 1.2.4.66.a — 2026-11-28

## Owner-reported result

The Owner reports that the .66.a workflows were tested sequentially on the live website and worked as expected, including synthetic-profile Messenger send/receive. One exception remains: the administrator notice “ЗМП: шемата за приватни пораки бара поправка; автоматското чистење е запрено...” continues to appear. The Owner reports that the Debugging page shows no Messenger ERROR or WARNING explaining it.

This is an owner-reported live result; no screenshot or exported diagnostic event was attached in this update. It records successful behavior for the flows the Owner exercised, not an independent assertion-level test report for every phase criterion.

## Messenger interpretation and status

- Functional Messenger send/receive: OWNER-CONFIRMED PASS for the synthetic profiles and actions tested.
- The notice / automatic retention-cleanup readiness: UNRESOLVED. The 2026-11-27 read-only diagnostic showed Messenger tables, columns, and indexes compatible, while the shared schema marker was stale (1.2.4.53.2) and retry was pending. The current lack of a corresponding Debugging ERROR/WARNING makes the displayed notice inconsistent with the available diagnostics; it does not prove the notice is false, nor does it prove scheduled retention cleanup works.
- Possible explanations remain a stale/false-positive health notice or a hidden schema/retention gate that is not currently producing a visible diagnostic event. There is not enough evidence to choose between them.

## Owner direction / change boundary

Keep the currently working functionality as-is for now. This record makes no code, database/schema, retry-option, message, or server changes. Do not claim the notice fixed or retention cleanup passed. Revisit only if the Owner supplies a new Messenger diagnostic event/evidence or explicitly resumes this issue.

The independent bug the Owner mentioned is outside this report and should be handled as the next task.

Documentation hash inventory: 04_RELEASES/VERSIONS/1.2.4.66.a/HASHES/SHA256_MESSENGER_OWNER_LIVE_UPDATE_2026-11-28.txt.
