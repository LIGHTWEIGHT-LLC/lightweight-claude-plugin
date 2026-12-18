# History, progress and actual records

Apply the [philosophy](philosophy.md) and [tool usage rules](tool-contracts.md). Read only what answers the request. Separate recorded observations, app estimates, planned projections and interpretation.

## Read progress

Use `get_training_history` for explicit timezone-bearing [from,to) intervals. Default reads cover accessible completed sessions and can omit manual/unlinked sets, incomplete sessions and unavailable workout definitions. Report coverage and omissions. For one exercise's raw sets including manual sets, pass its exercise_id or exact stored exercise_name, never both. Missing rows do not prove no training occurred.

Use `get_measurements` for dated raw measurements. Follow returned pages even after an empty filtered page. Stored weights/circumferences use kg/cm and timestamps UTC; present conversions accurately. Account access may exclude some measurement types, with omissions reported.

Use `get_body_composition` for available inputs and app-provided estimates. Explain returned reasons for missing metrics rather than filling them with zeros or guesses. These estimates are not medical measurements or diagnoses.

Use `get_lifts` for supported exercises and personal_records. PRs reflect non-rejected estimated 1RM entries with verification status; they are not a strength class. For weighted dips/pull-ups, added load and estimated total 1RM are different quantities. Report truncation; use raw training history for other exercises.

## Log performed sets

Require an explicit log request and actual performed values. Read the exact workout with `get_workout` for its current expected_revision and flattened entry_index, distinguishing repeated exercises and super-set children. Ask for missing actual weights, units, repetitions and timezone-bearing start/end times. Preserve optional actual effort, tags, rest or superset details when supplied. Per-set times must fit the supplied session interval; otherwise the explicit finish time dates the record. Planned prescriptions do not establish performed work, duration or completion.

Use `log_workout` only when intent and actual values are clear. Accessible workouts can be logged without a subscription count quota. Confirm the server receipt. Retry an uncertain result with the exact original UUID/payload including revision. For a revision conflict, reread and reconcile the performed exercise indexes before a new request; never relabel an exercise automatically. Ordinary logging is not a history migration service.

## Record a measurement now

Use `record_measurement` only for an explicitly supplied supported type, actual value and correct unit. It records now and cannot backdate or write every type available for reading. Clarify missing facts rather than estimating them. A concrete recording instruction needs no repeated confirmation. Free measurement recording uses the app's shared 10-record allowance; PRO and Premium record without that quota. Let the service enforce actual availability rather than counting conversation records. Explain a real quota refusal without claiming a save or bypassing it. Use one UUID and confirm the real receipt; explain actual validation or temporary failures without silently changing values.
