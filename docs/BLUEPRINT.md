# GHOST SHIFT · Product and engineering blueprint

## One decision before opening the shop

A small warehouse operator needs to know which shelf to check before releasing the morning orders. A robot can report that its job finished even when a separate inventory observation disagrees. The operator should be able to point to the disputed shelf, explain the conflict and leave a review note.

**Design hypothesis.** Seeing the claimed and observed locations together in the room will help a person locate the exception faster than reading a timeline. If the task only needs a timestamp, a conventional dashboard is sufficient.

## First playable scene

Use two marked shelf positions in a single reachable work area. Start with a user-placed, resettable local reference frame in Preview. Validate placement and input support before promising alignment to a real shelf. Two simple proxies are acceptable for the synthetic example. No automatic shelf recognition is assumed.

| Local demo time | Source | Observation |
|---|---|---|
| 02:12:00 | Dispatch | Job J17 sends tote T17 to shelf A |
| 02:12:20 | Robot | J17 reports completion at A |
| 02:12:25 | Shelf scan | T17 observed at A |
| 02:14:00 | Dispatch | Job J18 sends tote T18 to shelf B |
| 02:14:20 | Robot | J18 reports completion at B |
| 02:14:25 | Shelf scan | T18 observed at A |

Both jobs report success. One matches. One requires inspection. A discrepancy does not prove the robot caused it. The observation is historical and cannot establish where the tote is now. All sources in this example are synthetic.

## Experience contract

1. **Orient.** Establish the two locations. Keep the real surroundings visible. Show the synthetic replay label and a single start action.
2. **Replay.** Show J17 briefly, then J18. Follow recorded waypoints in time order. Distinguish interpolated motion from sampled positions. Never draw a route from a completion message alone.
3. **Investigate.** Pause on J18. Let the owner compare the reported destination B with the observation at A. Anchor each fact to its location and show the source, tote ID and time on demand. Provide replay and a direct jump to the discrepancy.
4. **Decide.** Let the owner mark T18 for a physical check. Show one local review note, with both locations and references. Do not mark the discrepancy resolved or update inventory.
5. **Recover.** Reset the scene or re-place the anchors without duplicating a review note. If tracking is unreliable, hide spatial claims and request realignment.

The exact inputs, visual style and pacing are open until the director returns the concept and the team validates Preview support. If time is short, retain the two-shelf comparison and review note. Cut decorative motion first.

## Data and verification

Use a local fixture with event ID, session, job, tote, event type, source, timestamp, shelf, optional waypoint and source reference. Track whether the observation window is complete. Keep observations immutable. Derive the review state separately from playback time. Never reveal later evidence while replaying an earlier moment.

| Evidence | Expected interpretation |
|---|---|
| Same tote observed at assigned shelf after completion within a complete window | Matched for that observation |
| Same tote observed at another shelf in that window | Location conflict, request inspection |
| Scan missing, stale, for another tote or window incomplete | Unverified, no claim of loss |
| Contradictory scans with no reliable ordering | Ambiguous, keep both sources |
| Exact duplicate event | Count once |
| Same event ID with divergent content | Quarantine and surface conflict |

Scope correlation by session and assignment. A shelf scan may refer only to a tote. Require exactly one matching assignment in the observation window. For this fixture use 30 seconds after completion, inclusive. This is a demo assumption. A review note is unique per session, job and evidence revision. Replaying cannot change source evidence. No live telemetry, external calls, autonomous corrective actions or persistent audit service are required.

## Acceptance plan · all NOT_RUN

| ID | Test | Pass condition |
|---|---|---|
| GS01 | Replay the base session | Two claims, one match, one review. A and B remain distinguishable |
| GS02 | Pause before 02:14:25 and resume | No premature conflict. Both source records visible after the scan |
| GS03 | Drop the T18 scan or replace it with T17 | T18 remains unverified |
| GS04 | Shuffle arrival order, duplicate events and inject a conflicting ID | Stable result for valid repeats, disputed ID isolated |
| GS05 | Scrub and mark twice | Exactly one review note, zero writes to source data |
| GS06 | Move viewpoint and reset placement | Markers stay registered or disappear pending realignment |
| GS07 | Record a clean Preview run | A first-time viewer can name the tote, both locations and next action without narration |
| GS08 | Compare timeline and AR with equivalent unseen scenarios | Record correct shelf, decision time and false confirmations. Counterbalance order. Make no improvement claim without evidence |

For each test retain the build identifier, Preview version, fixture, observed output and repeatable steps. Record failures too. Prior S0V1A experiments do not count as Lens results.

## Release checklist

- Verify current rules and retain the generated planning files alongside the actual Lens Studio project in the repository.
- Check original artwork, sound permissions, dependency disclosures and absence of credentials or personal footage.
- Capture the functioning Lens Studio Preview. Distinguish footage, reconstructed motion and editorial overlays.
- Verify the public video, repository access, English explanation and submission receipt separately.
