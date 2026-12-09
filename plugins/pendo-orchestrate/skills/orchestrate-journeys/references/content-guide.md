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
tool error and tell the user (saving HTML returns `field_not_editable`). A journey can hold at most **20 message steps** (emails and guides).

`updateOrchestrateGuideContent` only works on **HTML editor** guides.

- A guide added with `addOrchestrateJourneyGuideNode` always works.
- A copied guide works only if its source guide was an HTML editor guide. Otherwise the server rejects it:
  relay the error, point to the Orchestrate UI, and do not retry.

---

## Add a new guide step

1. Identify journey if needed, then `getOrchestrateJourneySteps`. Stop unless status is draft or review, or if
   `stepCount` is 20.
2. Pick the `edgeId` of the edge where the guide goes (the tool description explains how to resolve it).
3. `addOrchestrateJourneyGuideNode` with `journeyId` and `edgeId`. Optional: `guideName`, `durationInDays`,
   `rawHtmls` (one full HTML string per in-app step).
4. Keep the returned `guideId` and `journeyUrl`. Without `rawHtmls` the step is an empty placeholder.

Every call creates a **new** guide. It never attaches an existing one.

---

## Copy an existing guide into the journey

1. `listGuides` to find `sourceGuideId`. If two or more guides match the name, list them and ask the user.
2. `getOrchestrateJourneySteps` (same status and 20-step checks), then resolve `edgeId` as above.
3. `cloneOrchestrateJourneyGuide` with `journeyId`, `edgeId`, `sourceGuideId` (optional `name`).

The source can be a standalone guide or a guide in a journey, but must be in the **same application**. The server
rejects an NPS, form, watermark, Resource Center, announcement or email guide, and a guide with `editorType`
`html`. On rejection (`validation_error`), relay the reason and do not retry.

---

## Write or update guide HTML

1. `getOrchestrateJourneySteps`. The guide step's `messageId` is the `guideId` on
   `updateOrchestrateGuideContent` (a new step's `guideId` also comes back from the add or clone response).
2. Draft one HTML string per in-app step. If the `pendo-guide-creator` skill is installed, follow its HTML rules:
   `html-generation.md` always (skip its "Generate the Output Files" section), and `pendo-components.md` only
   for guides that collect answers (polls, ratings, free text).
   `rawHtmls` length must **match the guide's current step count**.
3. Call `updateOrchestrateGuideContent`. Then tell the user what the tool returned (`resultSummary`,
   `journeyUrl`); do not claim the guide was previewed in the UI unless the user did.

On save failure, read the **tool error message** first, then adjust and retry once.
