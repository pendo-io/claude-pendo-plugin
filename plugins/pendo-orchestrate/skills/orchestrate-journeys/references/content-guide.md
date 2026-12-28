# Guide content (Orchestrate journeys)

**Validation:** `updateOrchestrateGuideContent`, `addOrchestrateJourneyGuideNode` and `cloneOrchestrateJourneyGuide`
tool descriptions, parameter schemas, and error messages.
**This file:** workflow only, not the full validation contract.

Use when the user asks to **add, copy, write, or update** a guide step on a journey. Run
`references/identify-journey.md` first when editing an existing journey. For email steps, see
`references/content-email.md`.

On an existing journey, a guide is created **only** with `addOrchestrateJourneyGuideNode` or `cloneOrchestrateJourneyGuide`.
Never use `createGuideFromHtml` or another standalone guide tool: `addOrchestrateJourneyGuideNode` never attaches an
existing guide, so a standalone guide would stay outside the journey.

Journey must be in **draft or review** to add, copy or write a guide step. Other statuses are rejected: read the
tool error and tell the user (saving HTML returns `field_not_editable`).

`updateOrchestrateGuideContent` only works on **HTML editor** guides.

- A guide added with `addOrchestrateJourneyGuideNode` is an HTML editor guide, so it can be written. Only standard
  web applications are supported: in a mobile or extension app the tool returns a capability error. Relay it and
  point to the Orchestrate UI.
- A copied guide works only if its source guide was an HTML editor guide. Otherwise the server rejects it:
  relay the error, point to the Orchestrate UI, and do not retry.

---

## Add a new guide step

1. Identify journey if needed, then `getOrchestrateJourneySteps`. Stop unless status is draft or review.
2. Pick the `edgeId` of the edge where the guide goes.
3. `addOrchestrateJourneyGuideNode` with `journeyId` and `edgeId`. Optional: `guideName`, `durationInDays`,
   `rawHtmls` (one full HTML string per in-app step).
4. Keep the returned `guideId` and `journeyUrl`. Without `rawHtmls` the step is an empty placeholder.

Every call creates a **new** guide. It never attaches an existing one.

---

## Copy an existing guide into the journey

1. `listGuides` to find `sourceGuideId`. If two or more guides match the name, list them and ask the user.
2. `getOrchestrateJourneySteps` (same status check), then resolve `edgeId` as above.
3. `cloneOrchestrateJourneyGuide` with `journeyId`, `edgeId`, `sourceGuideId` (optional `name`).

The source can be a standalone guide or a guide in a journey, but must be in the **same application**. If the server
rejects it (`validation_error`), relay the reason and do not retry.

---

## Write or update guide HTML

1. `getOrchestrateJourneySteps`. The guide step's `messageId` is the `guideId` on
   `updateOrchestrateGuideContent`.
2. Draft one HTML string per in-app step, following the `pendo-guide-creator` rules when that skill is installed
   (`html-generation.md`; `pendo-components.md` only for guides that collect answers). Keep its tracking: a
   `pendo-button-*` or `pendo-close-guide-*` id and a `data-pendo-action` on every interactive element, and the
   `actions` script that reports `step.trackAction`. Follow its markup and script, but write no files and add no
   preview stubs. `rawHtmls` length must **match the guide's current step count**.
3. Call `updateOrchestrateGuideContent`. Then tell the user what the tool returned (`resultSummary`,
   `journeyUrl`); do not claim the guide was previewed in the UI unless the user did.

On save failure, read the **tool error message** first, then adjust and retry once.

After your last edit and before you summarize, run the readiness check once (`references/handoff.md`).
