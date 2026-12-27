# TreeSelectionLeadReceipt 1.0

[Download the distribution ZIP](./TreeSelectionLeadReceipt-v1.0.zip). Use the release ZIP, rather than the repository source snapshot.

A small offline compatibility rehearsal for Swing tree selection adapters. A tree's selected paths can stay the same while its path-to-display-row mapping changes. Calling only the mapper's update can make fresh row queries disagree with cached membership and lead-row queries. Conversely, applying the row refresh in contiguous mode can remove selected paths, including a synchronous selection callback. Comparing the final path set alone misses both.

This tool compares explicitly allowed operation sequences against an independent model and the actual JVM, preserves requested observations, and selects the smallest supported repair. It creates a standalone replay with the selected recipe, Java source, full trace and canonical final state. No existing application or actual tree is loaded.

## Quick start

Linux, Python 3.12, OpenJDK 21.0.13.1. No packages, network or accounts. Only headless, sequential synthetic data. Another JVM version or an unknown native mismatch is HOLD.

    python3 -B tree_selection_lead.py plan examples/01-mapper-refresh-preserves-paths-and-cached-rows.json --out receipt.json --export replay
    python3 -B tree_selection_lead.py check examples/01-mapper-refresh-preserves-paths-and-cached-rows.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir evidence

Output paths must be new. The executed example is in walkthrough/receipt.json and walkthrough/replay. Fixture 0 maps paths 0,1,2,3,4 to rows 0,1,2,3,4. The old adapter selects 0,1,2, remaps to 0,2,4,6,8 and invokes resetRowSelection. The candidate omits reset: selected paths are still 0,1,2, live rows 0,2,4, but cached rows are 0,1,2 and lead row is 2 instead of 4. The repair performs reset, restores the cached rows/lead row, keeps paths, and emits no tree-selection callback. Compare the two stage-2 snapshots.

## Contract

JSON keys: version 1; steps (1..8), each has old operation and choices (1..5, unique; index 0 is candidate); fixtures (1..4), each {"mapper":0}; views (1..60), each id, fixture, stage (0..step count), metric, target (old/candidate/soft). At least one hard view is required. Stage 0 is fresh model, mode 4. The finite allowed operations use {"op":"set","args":[2,0,1]}:

- set/add/remove: array of 0..6 path IDs, each integer 0..4; repeated tokens may occur. All paths are fixed synthetic rooted triples. No supplied object, arbitrary mapper, callback or tree.
- clear/noop/reset/restart: no arguments. Reset recalculates cached rows, not necessarily retaining all paths. Restart restores the initial mapper and model; increments epoch.
- mode: 1=single, 2=contiguous, 4=discontiguous. A mode property change is captured separately; no implied immediate path truncation.
- remap: changes installed mapper contents without calling reset; remap_reset: updates contents and then calls reset. mapper installs a mapper (including -1=no mapper) and does the model's own refresh. remap/remap_reset require an existing mapper.
- map IDs: 0=[0,1,2,3,4]; 1=[4,3,2,1,0]; 2=[0,2,4,6,8]; 3=[0,-1,1,2,-1]; 4=[-1,0,-1,1,2]; 5=[2,0,4,1,3]; 6=[-1,-1,-1,-1,-1]; -1 means no mapper. Hidden paths map to -1. Only those seven fixed injective-on-visible mappers.

Views can lock state (full stage), canonical_state, path membership, first/lead path, live_rows (sorted, null distinct from []), cached_rows (probed via isRowSelected, rows 0..8), min/max/lead row, per-path membership, path_rows, hidden_paths, expected_lead_row, cache_stale, lead_stale, live_contiguous, mode_violation, event membership/callback snapshot/count, change flags and evidence bytes. Inspect the example JSON or METRICS in the planner for exact spellings. Event order across callbacks is preserved; each event's added and removed membership is sorted. No reliance on undocumented event-member order. Path order itself is not exported generally; first and lead have independent meaning. The old trace and candidate trace include all stages. ready means within the checked scope, not that all semantic invariants are satisfied (a stale cache may be deliberately reproduced for comparison). Math contiguity of visible rows, hidden selection, and mode condition are separate.

Planner minimizes (number of changed operation sites, changed view values relative to candidate including soft views, choice-index vector) lexicographically, completing the first feasible edit-depth. --cap defaults to 10000 profiles of candidate vectors; incomplete depth is HOLD, never a claimed optimum. Reference scope HOLD, native discrepancy, or infeasibility have no selected export. Exit 0=match/repair (or receipt check verified); 3=HOLD; 2=invalid or I/O error. check reruns and verifies the complete receipt. It is not a signature or proof against malicious inputs.

## Observed version-specific behavior and HOLD

Oracle's TreeSelectionModel defines path set, mode, optional row mapper and lead; DefaultTreeSelectionModel documents path-change listeners, set-selection filtering, and row reset. Implementation choices such as which row run survives a reset, deferred mode narrowing, add's lead treatment, and null-vs-empty row arrays are recorded for the tested JVM, not cross-version guarantees. In our measured cases set uses the first path for a disallowed single/contiguous array; reset under mapped contiguous mode keeps the lowest contiguous row run; removing a visible gap may be incompatible. Row-only changes can produce no tree-selection callback. User interfaces may issue additional events; this is a model-only demonstration.

Scope guards block edits on unknown/unsafe-for-comparison states: remap without mapper, initial add of multiple distinct paths (unspecified first order), remove leaving multiple survivors (unspecified survivor order), pending single narrowing, stale cached contiguous edit, pending row contiguity, hidden-path contiguous add/remove. These are tool restrictions, not restrictions of the Java API; use explicit set or a separate refresh when appropriate. A guard is recorded before mutation and the remaining stages are blocked. They do not masquerade as Java exceptions.

**Separate version-specific actual exception:** on OpenJDK 21.0.13.1, the selected paths (1,4,2), after switching to contiguous mode and remapping visible rows to 0 and 2 while path 2 is hidden (-1), can throw ArrayIndexOutOfBoundsException during resetRowSelection. The observed cached rows after the exception are [0,2], lead row -1, three paths remain, no callback. This is a limited observation, not a claim of a universal API bug. The trace marks hidden_gap_reset_exception, ready=false and blocks later stages. The independent standalone regression reproduces the actual native exception:

    env LC_ALL=C LANG=C java -XX:ActiveProcessorCount=2 -Xmx128m -Djava.awt.headless=true tests/HiddenGapRepro.java

See verification/hidden-gap-repro.json. No exception is synthesized in the Java test. Unexpected native behavior is HOLD, not a successful repair.

## Verification

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py

The independent immutable path/row interval oracle exhaustively scores 250 contracts, 3,203 choice combinations, 4,079 real-JVM profiles and 17,488 stages with 1,325,159 scalar leaves equal; cap 15 HOLD / 16 proven one-edit depth. Broad sweep: 13,144 actual profiles, 75,542 stages, 377,710 path-membership observations, 21,400 callback snapshots and 37,286 changed-path memberships, zero mismatch. Stale cached rows 4,118, stale lead 3,744, mode-condition violation 5,029; 2,071 reset selections shrink, 3,770 cache-only refreshes without path callbacks. 48 actual hidden-gap reset exceptions become HOLD. Counts are synthetic observations, not real-world defect rates. CLI, standalone replays and rejected inputs are in verification/release.json. Distribution has checksums for all shipped files.

## Distinction and limits

The built-in selection class is the underlying mechanism; this project adds explicit before/after contract preservation, independent ledger, actual native comparison and minimum permitted edit with evidence. TreePathReceipt covers node movement and hierarchy notification; ListSelectionReceipt covers list numeric-index shifts. Neither is this path-to-display-row cache and row-continuity problem. No claim of patentability or general novelty; no arbitrary trees, real GUI, expansion events, selection of duplicated row mappings, concurrent mutations, serialization, filesystem trees, external Java execution, performance or cross-version guarantee. Tests use only generated path IDs, fixed mappers and fixed operations.

Primary API sources:
- [DefaultTreeSelectionModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/tree/DefaultTreeSelectionModel.html)
- [TreeSelectionModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/tree/TreeSelectionModel.html)
- [RowMapper](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/tree/RowMapper.html)
- [TreeSelectionEvent](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/event/TreeSelectionEvent.html)

MIT. See LICENSE.
