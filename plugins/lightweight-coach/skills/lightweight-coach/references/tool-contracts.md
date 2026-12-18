# Using the Lightweight! tools

Live tool schemas describe supported fields and limits. Server responses determine access and results. These notes explain how to use the available operations responsibly; they do not add tools, permissions or account features.

## Connection, access and complete reads

Use the packaged Lightweight connection and host-supported sign-in/consent. Never collect passwords or tokens in chat. Reconnect for missing or expired permissions. An unknown plan or unavailable subscription check is not evidence that the account is Free. Explain actual content/feature restrictions without purchase pressure or attempts to bypass limits.

Follow returned cursors with the same filters and interval, including after an empty filtered page. Respect omissions, truncation and analysis coverage. If a changed program invalidates its cursor, restart rather than mix snapshots. A single page's complete flag is not a guarantee that omitted items became available.

For “my/current program,” use `get_training_library.active_program`; an explicitly selected accessible program is also valid. A newly created program is not automatically active.

## Available operations

| Tool | Use and important boundary |
| --- | --- |
| `get_my_profile` | Read relevant account context and reported plan. Avoid an unnecessary profile dump. |
| `search_exercises` | Resolve canonical catalog IDs; keep candidates associated with their query and clarify ambiguous matches. Catalog descriptions are English. |
| `show_workout` | Show one ready canonical `draft` as a native workout card with known prescriptions/notes, previews and video played inside the card only after Play. Catalog-only, `exercises:read`, normal account request limit; Free/unknown access works without a paid lookup, analysis budget or training write. No saved identity or storage assertion. Follow the card/language rules below. |
| `get_training_library` | Read accessible program or standalone-workout summaries and active-program status. |
| `get_training_program` | Read an identified saved program across all pages, with its omissions and completeness information. |
| `get_workout` | Read the current definition/revision and flattened leaf indexes. Repeated exercises and super-set children remain distinct. |
| `get_program_templates` | Browse accessible app templates, separate from the user's saved library. |
| `get_program_template` | Read a template; it is not editable through this read, copied or activated by it. Premium coaching templates are excluded. |
| `get_workout_analysis` | Analyze one own saved `workout_id` or one canonical standalone `draft` definition. No weekday, parent program, second session or UUID is required. Returns `source:planned_workout`, daily muscle classes and five-grade session fatigue, with no weekly spectrum/fatigue. Saved reports carry the actual workout ID/revision; drafts carry `saved:false`, a normalized-content fingerprint and local `draft:workout:1` reference. Same PRO/Premium access, `programs:read` and shared account analysis budget as program analysis. No training or receipt write. |
| `get_training_program_analysis` | Analyze exactly one saved own `program_id` or unsaved `draft: {workouts: [...]}` using canonical creation fields. Draft results have `saved:false`, a normalized-draft fingerprint and local workout references, without saved program IDs/revisions. Report actual projections, coverage, assumptions and unavailable reasons. |
| `preview_training_program_analysis` | Compare supported proposed edits using current workout revisions. The preview does not save changes or authorize a write. |
| `create_training_program` | Save an explicitly requested program with ordered workouts. Creates Free definitions, without activation or completed-session logging. |
| `create_workout` | Save an explicitly requested standalone workout or append to an identified own program. Does not replace an occupied weekday. |
| `update_workout` | Apply an approved edit with the current revision. An exercises value replaces the entire list; omitted fields stay unchanged. Membership/order and other unedited metadata are preserved. |
| `get_training_history` | Read an explicit timezone-bearing [from,to) interval. Default session history and exercise-filtered raw sets have different coverage; report it. Use exercise_id or exact stored exercise_name, not both. |
| `get_measurements` | Read dated raw measurements within access boundaries. Stored units are kg/cm; timestamps are UTC. Preserve omissions and missing values. |
| `get_body_composition` | Read app estimates and their available inputs. Report missing metrics with returned reasons; these are not clinical measurements. |
| `get_lifts` | Read supported lifts and estimated personal records with verification status. Keep added load distinct from total estimated 1RM and report truncation. |
| `log_workout` | Record explicitly supplied actual sets and session times against an eligible workout and its current revision, without a subscription count quota. A plan alone does not establish performance. |
| `record_measurement` | Record a supplied supported native measurement and explicit unit now. Free uses the shared 10-record allowance; PRO/Premium have no recording quota. Let the service enforce actual availability. No historical dating or paid-only read-type writes. |

## Faithful program fields

Use canonical exercise IDs and the live schema's supported fields. An ID match is not automatically a faithful match to the intended movement or variant. Explain a meaningful approximation, its note-only details and its analysis limitation before writing, and obtain agreement unless the user already approved that exact representation. Do not treat a note about a different movement as a different engine input. A planned exercise uses at most one of reps, reps_range or duration_seconds. Keep unknown values unspecified. For a super-set, group sets apply to each child; other prescriptions/rest are per child. Do not create nested groups or guess inherited values.

Search candidates and uniquely catalog-matched workout/program/template leaves can include optional native `image_url` references, including superset children. A reference does not guarantee asset or host availability and does not open a gallery. Use `show_workout` for the ready presentation below. Reconstruct canonical draft/save exercise objects from supported prescription fields and exercise IDs: never copy read-only leaf names, `image_url`, `video_url`, `entry_index`, revisions, labels or other response metadata into them. Superset group names and notes remain supported definition fields. Keep unresolved leaves visible in useful text and resolve their IDs before calling the card; do not guess an ID or drop an entry for media.

Working weights, different per-set prescriptions, tempo and other unsupported planned details belong verbatim in the exercise note. Explicit zero rest must also remain in that note, with rest_seconds omitted, because the planned timer still calculates normal rest. Explain this limitation. Omitted rest is not zero; actual logged rest can be zero. If a note cannot retain a detail faithfully, clarify the representation before saving.

Include relevant note-only weights or per-set details before the single concrete save question. Follow the main skill's ready-draft offer, existing-authorization and declined-offer rules; approval that a plan is suitable alone does not request storage.

## Workout card presentation and language

Call `show_workout` when presenting a ready canonical workout, or when the user asks to show a concrete saved workout. A ready program can show the workouts relevant to the request. Pass its exact supported standalone definition in `draft`, preserving order, repeated exercises, supersets, group sets/notes, prescriptions and note-only details. An authorized saved read first uses `get_workout` under its existing owner/access rules; project only the supported definition fields into the card. Do not call more account tools solely for media. No `workout_id`, `request_id`, source URLs or read metadata belong in this input. The card itself makes no claim that the definition is saved, analyzed or performed.

This read needs no separate display permission, works with Free or unknown access and spends no paid analysis budget. Continue the supported analysis/refinement workflow; a card never supplies analysis coverage or a fatigue grade. An actual denied/unavailable analysis leaves useful coaching and this card available. Search candidates, intake, provisional direction and short save acknowledgements do not create cards. Respect text-only requests. When the tool is missing, genuinely unsupported or returns an actual error, give useful text without repeated media queries, manual MCP setup, substituted assets or duplicate Markdown photos. A normal JSON response or absent render acknowledgement does not establish display failure; do not claim inspected pixels you have not seen.

Use the conversation language with optional outer `display:{locale: ...}`, beside `draft`. EN/TR, including regional tags, use official copy; no translation pack is needed. For another known language, lazily read the public [English media source](workout-media-translations.en.json), or `lightweight://workout-media-translations/en.json` when the host supports MCP resource reading, reusing whichever is already in context. Translate all **13** values while preserving the exact keys and pass the complete plain-text map as `display.translations`. This public source needs no account call or analysis budget. Do not confuse it with the separate 96-key analysis pack.

Locale tags are well-formed BCP 47, at most 35 characters. Values are nonblank plain text, at most 1024 characters each; only the 13 known keys are accepted. Native EN/TR ignore valid supplied overrides. Other languages use a complete assistant translation pack; a missing/partial pack uses uniform English with `source:fallback` and `requested_locale`. If source access or the existing 65536-byte request cap prevents a usable pack, send the known locale without translations and give useful text; never alter or omit athlete values to fit translations. Reconstruct input `display` from `locale`/`translations`, excluding returned `source`/`requested_locale`. Keep display out of prescriptions and save inputs. Explicit language survives host/theme updates; native video controls use browser-owned language.

Previews load as ordinary images. Video never receives a source or starts before the user presses Play; it then uses native controls inside the card. Close, another clip or a new result stops and clears it. Missing or blocked assets retain names, prescriptions and notes. An actual video failure offers retry and an Open video link to that same vetted catalog provider. Host opening/refusal is host-controlled; do not assert a successful transition without evidence. Do not build URLs from translated names, use videos as thumbnails, proxy/rehost media, replace assets or promise a host-policy override.

## Complete workout or program analysis

Choose the actual requested scope. For one supplied/designed session or a one-session program, use `get_workout_analysis` on its actual saved ID or a single canonical draft and follow [one workout](workout.md). Daily analysis uses the same standalone creation bounds and normalization without requiring days. Apply the material-dose gate to the session before finalizing personalized prescriptions; sufficient context needs no questionnaire. Actually analyze and, when needed, refine/reanalyze the unsaved workout before presenting it as finished. Interpret daily muscle classes, session fatigue and coverage without inventing weekly spectrum findings.

Follow [display language](analysis.md#display-language) for the optional outer `display` argument on all three analysis operations. Rebuild that input from `locale`/`translations`; never send returned `source`/`requested_locale`, move the pack inside prescriptions or use it to choose engine classes or note IDs.

Before finalizing a new multi-workout program design, analyze its actual `draft.workouts` with `get_training_program_analysis`; no request UUID or temporary save is needed. The draft uses the same canonical prescription/superset validation and bounds as creation, and weekly analysis needs at least two workouts on distinct recognized weekdays. Label `draft:workout:N` references as local to that unsaved report. Refine a poorly matched dose using athlete context and actually analyze the revised definitions. Draft reads and saved reads/previews share the same paid-access checks and account analysis budget. Actual access/service failure means unverified guidance with a useful next step, never a successful calculation.

After an authorized save succeeds, continue supported analysis with the receipt's actual subject: a standalone `workout_id` or one-entry program's `workouts[0].id` for daily analysis, or the returned program ID for a relevant multi-workout week. Follow [analysis and presentation](analysis.md). Interpret the returned results in context and explain whether to retain the plan, propose a targeted change or clarify material uncertainty. Keep receipt, analysis access, schedule coverage and native display as separate outcomes. Do not reopen approved values/intake, wait for an extra analysis request, invent days or sessions, duplicate a save after analysis failure, or redraw the engine report through a generic visualization workflow. A report or the previous save request does not authorize new edits.

## Reliable writes and failures

Use one generated request UUID per logical write and retain the exact payload, including revision. Claim success only from a successful server receipt. After a timeout or uncertain response, retry that unchanged request/UUID. A conflicting UUID or missing saved target requires reconciliation; do not create a new request merely to evade uncertainty or recreate a missing target automatically.

For a revision conflict, reread the target and reconcile the proposed or performed values. A changed proposal needs approval of its actual contents. A genuinely new reconciled operation uses a new UUID. Do not submit a stale revision with newly inferred data.

Multi-workout updates are separate writes with separate receipts. A preview does not make them atomic. Do not silently clear occupied days, claim rollback or clone a program to bypass a conflict. Agree any necessary intermediate schedule changes, and report a partial outcome precisely.

Explain the actual error and useful next step. Use supported reconnection for authentication/permission issues, returned retry guidance for temporary failures, and explicit clarification for invalid values or targets. Do not change a user's value, date, unit or exercise without agreement, manufacture a receipt, or split operations to evade account limits.

Program-level metadata edits, activation, deletion, sharing, historical migration, nutrition/photos, personal-coaching synchronization and clinical diagnosis are unavailable through these tools. Help with the supported next step instead of improvising an unrelated write.
