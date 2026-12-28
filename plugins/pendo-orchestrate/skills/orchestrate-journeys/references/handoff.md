# Handoff and activation

Use after you build or edit a journey (run the check once, after your last edit and before you summarize), and when the
user wants to **go live**, **activate**, or ask what is left before sending.

Run `references/identify-journey.md` first when the journey was not just created in this conversation.

Activation and capability boundaries — see **Capability boundary** in `SKILL.md`.

---

## Pre-activation check

1. Call `checkOrchestrateJourneyReadiness` first. Pass `journeyId`, or `journeyName` plus `appId`. If the answer lists
   several matching journeys, ask the user which one and call again with that `journeyId`. If the tool is not in your
   tool list, say the readiness check is not available here, give no go-live verdict, and point the user to Orchestrate
   to review the journey and go live.
2. Show the answer as returned: the verdict first, then the blockers with their fixes, before anything else. Do not
   paraphrase the fixes and do not re-audit what the tool already checks.
3. Offer to fix a blocker only when an MCP tool covers it. Route to `references/configuration.md`,
   `references/content-email.md` or `references/content-guide.md`, then call the tool again.
4. Ask the user to confirm by hand only what the tool does not cover: its "Check in Orchestrate" lines, and anything it
   says it could not check or does not check.
   - Not readable via get tools: custom conditional-split rules, HTML guide steps and integrated (third-party) emails.
     Pendo HTML emails (`getOrchestrateEmail`) and saved-segment split rules are readable. If they care about an
     unreadable item, ask them to verify in Orchestrate UI.
   - If no MCP tool covers the item — say so; do not guess about the UI.
5. Close with what the tool returned, what it did not check (say what its answer says), and that going live, resuming
   and pausing are the user's steps in Orchestrate UI. Never say the journey is ready or safe.

---

## Customer KB (optional pointers)

- [Create and customize a journey](https://support.pendo.io/hc/en-us/articles/28029722249115-Create-and-customize-a-journey) — goals, segments, throttling, templates
- [Monitor journey results](https://support.pendo.io/hc/en-us/articles/28064439051547-Monitor-journey-results) — after activation
