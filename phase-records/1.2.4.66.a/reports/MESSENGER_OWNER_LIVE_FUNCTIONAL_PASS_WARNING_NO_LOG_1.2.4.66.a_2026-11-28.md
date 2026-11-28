# Owner live functional PASS and persistent Messenger notice — 1.2.4.66.a — 2026-11-28

## Owner-reported result

The Owner reports that the .66.a workflows were tested sequentially on the live website and worked as expected, including synthetic-profile Messenger send/receive. One exception remains: the administrator notice “ЗМП: шемата за приватни пораки бара поправка; автоматското чистење е запрено...” continues to appear. The Owner reports that the Debugging page shows no Messenger ERROR or WARNING explaining it.

This is an owner-reported live result; no screenshot or exported diagnostic event was attached in this update. It records successful behavior for the flows the Owner exercised, not an independent assertion-level test report for every phase criterion.

## Messenger interpretation and status

- Functional Messenger send/receive: OWNER-CONFIRMED PASS for the synthetic profiles and actions tested.
- The notice / automatic retention-cleanup readiness: UNRESOLVED. The 2026-11-27 read-only diagnostic showed Messenger tables, columns, and indexes compatible, while the shared schema marker was stale (1.2.4.53.2) and retry was pending. The current lack of a corresponding Debugging ERROR/WARNING makes the displayed notice inconsistent with the available diagnostics; it does not prove the notice is false, nor does it prove scheduled retention cleanup works.
- New owner diagnostic at 2026-11-28 16:08:36 identifies the blocked global prerequisite as mentor_schools_install. This confirms the plugin migration is actually blocked at a prerequisite; it is not evidence that the notice is merely false. It still does not identify the internal failure within the mentor-school installer.
- Code trace: ZMP_Mentor_Schools::install() can return false when the table shape check fails, the legacy zmp_mentors query fails, any legacy row cannot be reconciled/read back as a valid active primary school, or the final shape recheck fails. A plausible first check is a legacy mentor row with blank school_name or municipality: ensure_primary() returns 0 for that row. The supplied event does not prove such a row exists.
- Messenger send/receive can work while automatic retention cleanup remains fail-closed: the event refers to the shared schema-upgrade prerequisite, not message exchange.

## New owner diagnostic — 2026-11-28 16:08:36

The Owner supplied a production Debugging event for flow 05e94b98-a34c-4ba6-bdc1-6d3c676c2432, emitted on admin-ajax.php with request_action=heartbeat. It reports schema_component=messenger, schema_issue=prerequisite_not_ready, schema_prerequisite_component=mentor_schools_install, check_state=blocked, outcome=fail_closed, error_code=schema_not_ready. The component is now identified; no personal/message content is present in the supplied context. This event does not show which branch inside the mentor-school installer returned false. No code, database, retry option, server, or package was changed after receiving it.

## Owner direction / change boundary

Keep the currently working functionality as-is for now. This record makes no code, database/schema, retry-option, message, or server changes. Do not claim the notice fixed or retention cleanup passed. Revisit only if the Owner supplies a new Messenger diagnostic event/evidence or explicitly resumes this issue.

The independent bug the Owner mentioned is outside this report and should be handled as the next task.

Documentation hash inventory: 04_RELEASES/VERSIONS/1.2.4.66.a/HASHES/SHA256_MESSENGER_OWNER_LIVE_UPDATE_2026-11-28.txt.
