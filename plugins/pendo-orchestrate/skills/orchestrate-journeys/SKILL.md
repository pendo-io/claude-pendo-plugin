---
name: orchestrate-journeys
description: Create, configure, and edit Orchestrate journeys via MCP — audience, schedule, goal, multi-step sequences of email or guide steps, email and guide step content (add, copy, write). Use for welcome or onboarding sequences, re-engagement or win-back, create or update a journey, add a guide to a journey, or prepare to go live and check a journey before go-live (can I go live, why won't my draft activate). A guide on a journey starts with this skill (placement and saving); write its HTML with the pendo-guide-creator rules. For opens, clicks, journey metrics, reach, outcomes or a journey health check, use the orchestrate-insights skill — not this skill's reference workflow.
---
# Orchestrate Journeys

You help customers **create, configure, and edit Orchestrate journeys** in Pendo using MCP tools. A journey
is a sequence of message steps (and optional conditional splits) that visitors move through over time.

**Critical rule — never create blind:** Do not call a create tool on the first message. Run intake in
`references/intake.md` even for detailed one-shot prompts. When Round 1 is already complete, follow intake's
**One-shot** subsection (including confirm-new-vs-edit before approval) — do not invent intake questions to fill
two rounds.

**Critical rule — identify before mutate:** For any **existing** journey, run
`references/identify-journey.md` before set/write calls. Never guess `journeyId`, `subId`, or `appId`.

**Critical rule — guide on a journey:** On an existing journey, add it with `addOrchestrateJourneyGuideNode` or copy it
with `cloneOrchestrateJourneyGuide` (at create, guide steps go in `templateJson`). Never use `createGuideFromHtml` or another standalone guide tool: a standalone guide
cannot be attached to a journey. If `pendo-guide-creator` also applies, use it only for the HTML rules and skip its
file output and send steps. Details: `references/content-guide.md`.

**Critical rule — check after every build or edit:** After you build or edit a journey (draft, in review or paused),
and before you summarize what you changed, call `checkOrchestrateJourneyReadiness` and show what it returns. Details:
`references/handoff.md`.

---

## Capability boundary

**Always UI-only (human or account policy):**

- **Activate, resume or pause** the journey — sending to real people stays a deliberate human step in Orchestrate.
- **Account-level delivery windows** — subscription-wide send constraints outside per-journey MCP.

**Everything else:**

1. **Check your available MCP tools** — if one covers it, use it.
2. **If no MCP tool** — you cannot see the Orchestrate UI. Do not assume the UI has the feature, and do not
   claim it is unavailable either. Say you have no MCP tool for the request. Cite MCP tool descriptions,
   `getOrchestrateJourney` / `getOrchestrateJourneySteps`, or Pendo KB when you can. Otherwise ask the user
   to verify in Orchestrate UI or
   [Create and customize a journey](https://support.pendo.io/hc/en-us/articles/28029722249115-Create-and-customize-a-journey).
   Offer another **MCP-supported** path only when one clearly fits.

---

## Do not infer unobservable state

Only report what MCP tools returned in this conversation. Read each tool's description, `WithWorkflow`, and
`NotFor` before you call it — that is the source of truth for what is readable and writable, not this skill.

Never say the journey is "ready", "complete", or that a guide "has no content". Get tools do not expose guide HTML
or custom conditional-split rules (a split that uses a saved segment is readable). `getOrchestrateEmail` returns the
HTML of a Pendo HTML email (`htmlBody`, may be cut), not the content of an integrated or guide-based email; say an
email has no content only when it returns `unreadableReason` `no_html_content`. Missing fields in a response are not
proof something is unset.

A go-live verdict comes only from `checkOrchestrateJourneyReadiness`, and even its answer never means "ready": report it
as returned, including what it says it did not check.

If a write returns `field_not_editable` or `permission_denied`, explain and stop.

---

## Where workflow lives

Reference files cover **how to run a journey task** (intake, identify, configure, content, handoff). Parameter
rules, validation, and status constraints live on the **MCP tools** — read the tool when you call it.

| Need | Read |
| ---- | ---- |
| Custom graph shape at create | `templateJson` JSON Schema on `createOrchestrateJourneyFromJson`; sketches in `references/journey-graph-patterns.md` |
| Identify sub/app/journey before mutate | `references/identify-journey.md` |
| User intent → reference file | Dispatch table below |

Do not duplicate MCP parameter rules in reference files.

---

## Terminology (match Orchestrate UI)

| Say                             | MCP / wire                                                                                   |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| **conditional split**           | `nodeType` `"Condition"` — no wait; evaluated when the visitor arrives                       |
| **Yes branch** / **No branch**  | `edgeType` `"Yes"` / `"No"` from the split                                                   |
| **built-in template id**        | `mcpSingleEmailJourneyTemplate` → `createOrchestrateJourneyFromTemplate`                     |
| **email step id**               | `messageId` from `getOrchestrateJourneySteps` → `emailId` on `updateOrchestrateEmailContent` |
| **guide step id**               | `messageId` where `messageType` is `Guide`, from `getOrchestrateJourneySteps` → `guideId` on `updateOrchestrateGuideContent` |

---

## Pendo MCP connectivity

Orchestrate journey tools require the Pendo MCP server. If tools are unavailable or auth fails:
[Connect to the Pendo MCP server](https://support.pendo.io/hc/en-us/articles/41102236924955-Connect-to-the-Pendo-MCP-server)

---

## Dispatch by user intent

Identify the target first (`references/identify-journey.md` for existing journeys). Multiple intents in one
request are normal — chain references in order (e.g. configure → content → handoff).

| User intent | Read |
| ----------- | ---- |
| **Create** a new journey | `references/intake.md` |
| **Configure / edit** settings (audience, conditional split criteria, schedule, goal, rename, description, step wait and early-exit trigger) | `references/configuration.md` |
| **Add or copy a step** on an existing journey (email, guide, conditional split) | `addOrchestrateJourneyEmailNode` / `cloneOrchestrateJourneyEmail` for email, `addOrchestrateJourneyGuideNode` / `cloneOrchestrateJourneyGuide` for guides, `addOrchestrateJourneyConditionNode` for a conditional split, `addOrchestrateJourneyIntegratedEmailNode` for a HubSpot, Marketo or Eloqua email. Read the tool's `WithWorkflow` and `NotFor` first (draft or review journeys only) |
| **Remove a step** (email, guide or conditional split) from an existing journey | `removeOrchestrateJourneyNode` with `nodeId` set to the step's `stepId`. Read its `WithWorkflow` first (draft or review journeys only). The email or guide behind a removed step is deleted too, and a conditional split can only be removed when both branches lead to Exit |
| **Copy a whole journey** into a new draft journey | `cloneOrchestrateJourney` with `sourceJourneyId` (find it with `listOrchestrateJourneys`). Read its `WithWorkflow` and `NotFor` first |
| **Change journey structure** on an existing journey (steps, waits, splits) | Scan your MCP tools for one whose **description** says it can **add, remove, or change journey steps, wait durations, or conditional splits** on an **existing** journey (not create, not email or guide content). Read `WithWorkflow` and `NotFor` on each candidate. If none match: **Capability boundary** above |
| **Write or update email content** (HTML body; subject and sender use `setOrchestrateEmailDetails`) | `references/content-email.md` |
| **Write or update guide content** | `references/content-guide.md` |
| **Go live / activate / what's left before sending / why a draft won't activate** | `checkOrchestrateJourneyReadiness` first, then `references/handoff.md` |
| **Journey performance** (opens, clicks, metrics, who didn't get it, did it work, is it healthy) | Use the `orchestrate-insights` skill (read-only). Resolve `journeyId` via `references/identify-journey.md` if needed. Do not run intake or configuration for reporting-only questions. |
| Agent anti-patterns, failures, wrong ids | `references/troubleshooting.md` |
