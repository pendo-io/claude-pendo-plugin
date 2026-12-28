# Configure journey settings

Use when the user wants audience, conditional split criteria, schedule, goal, rename, description, or email or guide step wait and trigger changes on an existing journey
(`references/identify-journey.md` first).

Only run steps the user asked for (or explicitly confirms now). Follow each set tool's workflow in its MCP
description — do not duplicate parameter rules here.

---

## Audience — `setOrchestrateJourneySegment`

Follow `setOrchestrateJourneySegment`'s **`WithWorkflow`** in its MCP description — do not guess `segmentId`.
In practice:

1. `references/identify-journey.md` — resolve `journeyId` (and `subId` / `appId` if needed).
2. **`segmentList`** — pass a `substring` from the user's segment name or phrase (e.g. "power users"). Do not
   pass a display name as `segmentId`.
3. **One match** — use that segment's `id`. **Two or more** — STOP; list candidates (`id`, `name`) and ask the
   user to pick. **Zero matches** — see segment creation below (or ask for a different name).
4. **`setOrchestrateJourneySegment`** — `journeyId` + chosen `segmentId`. Pass `reachInactiveVisitors` or
   `retainVisitorsAfterEntry` only when the user explicitly asked; omit otherwise.

Map plain language to segment flags when the user asks:

| User might say | Parameter |
|----------------|-----------|
| "include inactive visitors", "new signups without activity yet" | `reachInactiveVisitors: true` |
| "entry segment only", "don't kick people out if they leave the segment" | `retainVisitorsAfterEntry: true` |
| "must stay in the segment", "drop if they leave the segment" | `retainVisitorsAfterEntry: false` |

### Segment creation (when `segmentList` returns zero matches)

If the user wants a **new saved segment** and `buildPendoSegment` / `createSegment` are on your MCP tool list:

1. Draft audience rules with the user in plain language.
2. **`buildPendoSegment`** — validate the definition; read the tool description for the `definition` shape.
3. Confirm the segment name and rule summary with the user.
4. **`createSegment`** — persist; use the returned `id` as `segmentId`.
5. **`setOrchestrateJourneySegment`** — attach to the journey.

If those tools are not on your tool list, say you have no MCP tool to create segments — user can create one in
Pendo and retry with the segment name.

---

## Conditional split Yes criteria — `setOrchestrateJourneyConditionNodeRule`

**Not** journey entry audience (`setOrchestrateJourneySegment` above). Sets who follows the **Yes** branch on an
existing conditional split.

Follow `setOrchestrateJourneyConditionNodeRule`'s **`WithWorkflow`** in its MCP description.

In practice:

1. `references/identify-journey.md` — resolve `journeyId` (and `subId` / `appId` if needed).
2. **`getOrchestrateJourneySteps`** — `stepId` where **`stepType` is `condition`**. If several splits exist and
   the target is unclear, STOP and ask which split.
3. **Set saved-segment criteria:** resolve `segmentId` with **`segmentList`** (steps 2–3 under **Audience**
   above), then **`setOrchestrateJourneyConditionNodeRule`** with `journeyId`, `stepId`, and `segmentId`.
4. **Set custom criteria (no saved segment):** **`setOrchestrateJourneyConditionNodeRule`** with `journeyId`,
   `stepId`, and `definition`: same rule format as `buildPendoSegment`; the entities it uses must already exist.
5. **Clear criteria:** **`setOrchestrateJourneyConditionNodeRule`** with `clearCriteria: true` only — do not
   pass `segmentId`, `definition` or call `segmentList`.

Pass exactly one of `segmentId`, `definition` or `clearCriteria`.

---

## Schedule — `setOrchestrateJourneySchedule`

**Tip:** aim for the top of the hour (`:00`) when setting a start time — reduces friction at activation (not
enforced by MCP).

---

## Goal — `setOrchestrateJourneyGoal`

Search for the goal (page, feature, or track event) with `listCountables` or `searchEntities` per the tool's
`WithWorkflow`, disambiguate if multiple matches, then set — do not guess `itemId`.

---

## Step wait and early-exit trigger (email or guide step)

- **`setOrchestrateJourneyMessageDuration`** — `durationInDays` on an email or guide step: how long the step waits
  (email) or stays eligible (guide) before the journey continues. `stepId` (graph node id) from
  `getOrchestrateJourneySteps`.
- **`setOrchestrateJourneyMessageTrigger`** — makes the step continue early when an event happens, in addition to
  its duration. Takes `stepId` and one rule `definition`, same shape `buildPendoSegment` accepts; entities must already exist. Replacing a
  trigger is supported, **removing one is not**, and `getOrchestrateJourneySteps` does not return triggers.

Both work on **draft, review or paused** journeys (not active, completed or disabled). Follow each tool's
`WithWorkflow`. Not for the journey start date (`setOrchestrateJourneySchedule`).

---

## Name and description

Use `setOrchestrateJourneyName` and `setOrchestrateJourneyDescription` — read each tool's MCP description when
you call it.

After configuration, summarize what was set. Do not claim the journey is ready to activate — see
**Do not infer unobservable state** in `SKILL.md`. Then run the readiness check once, after your last edit and before
you summarize (`references/handoff.md`).
