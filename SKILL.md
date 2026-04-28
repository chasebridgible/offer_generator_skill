---
name: offers
description: Generate or refine high-converting offer blueprints using Alex Hormozi-inspired offer engineering from $100M Offers. Use when Codex needs to turn a business, product, service, course, coaching program, software product, local service, B2B offer, B2C offer, or existing sales offer into a structured offer with market/avatar selection, dream outcome, value equation analysis, problem-solution mapping, delivery stack, premium pricing, bonuses, guarantee, scarcity, urgency, naming, and launch-ready copy assets.
---

# Offers

Given a free-form business, product, service, or existing offer description,
produce two files in the current directory:

1. `OFFER_BLUEPRINT.md` - the complete offer design and economic logic
2. `OFFER_COPY_ASSETS.md` - names, hooks, sales copy blocks, objection handling,
   and a first test plan

Execute each phase in order. Do not skip phases. Do not proceed past a STOP until
the required input is in context, unless the user explicitly says to make
assumptions. Label assumptions as `(assumed - verify)`.

## References

Load these only when needed:

- `references/offer-framework.md` - required before Phase 4. Contains the detailed
  Hormozi-inspired market, value equation, trim/stack, pricing, guarantee,
  scarcity, urgency, bonus, and naming rules.
- `references/output-schemas.md` - required before writing either output file.
- `references/worked-example.md` - optional calibration if extraction quality is
  unclear.

## Non-Negotiables

- Do not fabricate proof, testimonials, revenue numbers, customer results,
  waitlists, capacity limits, deadlines, or scarcity.
- Do not recommend fake urgency or false scarcity. Use only real capacity,
  cohort cadence, expiring bonuses, seasonal campaigns, or genuine opportunity
  windows.
- Do not make medical, financial, legal, income, employment, or weight-loss
  claims without asking for compliance constraints and proof.
- Do not compete on price by default. Increase perceived and real value before
  recommending a premium price.
- Do not describe only features. Translate features into the prospect's desired
  end state, status gain, faster win, reduced risk, or reduced effort.
- If proof is weak, create a proof plan and guarantee candidates rather than
  pretending the offer already has authority.

---

## FILE_WRITE_GUARD

Call this procedure before writing either output file. Substitute the actual
filename.

    FILE_WRITE_GUARD(filename):
      Check if filename exists in the current directory.
      If it exists:
        Ask the user: "filename already exists. Overwrite, rename to filename.bak, or abort?"
        Overwrite -> proceed.
        Rename -> rename the existing file to filename.bak, then proceed.
        Abort -> stop execution entirely.
      If it does not exist -> proceed to write.

---

## Phase 0: Resume Detection

Before anything else, check for existing output files:

1. Does `OFFER_BLUEPRINT.md` exist?
2. Does `OFFER_COPY_ASSETS.md` exist?

**Both missing:** Proceed to Phase 1.

**OFFER_BLUEPRINT.md exists, OFFER_COPY_ASSETS.md does NOT:**
Read `OFFER_BLUEPRINT.md` into context. Skip Phases 1-10.
Tell the user: "Found existing OFFER_BLUEPRINT.md - skipping to copy asset generation."
Jump to Phase 11.

**Both exist:**
Ask the user: "Both offer output files already exist. Regenerate from scratch, or abort?"
Regenerate -> proceed to Phase 1. `FILE_WRITE_GUARD` will handle overwrites.
Abort -> stop.

---

## Phase 1: Accept Input

Use interactive questions if the runtime provides a question tool. Otherwise ask
plain text questions and wait for the user.

Check the user's current message or invocation arguments:

- Contains a file path: read it.
  - File not found -> tell the user and ask them to paste the offer/business
    description directly. STOP.
  - File found but not a business, product, service, or offer description -> tell
    the user it does not look like offer input and ask for inline text. STOP.
  - File found and relevant -> use it as the input.
- Contains a business/product/service description or an existing offer -> use it.
- Contains only a niche or vague idea -> use it, but mark most sections PARTIAL.
- Neither -> ask:
  "Paste the business, product, service, or existing offer. Include who it is for,
  what outcome they want, what you deliver, current pricing if any, proof/results,
  constraints, and anything you refuse to promise."

STOP. Do not proceed until offer context is in scope.

---

## Phase 2: Extraction

Map the input against the 16 OFFER_BLUEPRINT sections. For each section assign:

- **EXTRACTED** - specific, real content present
- **PARTIAL** - some useful content present, but vague or incomplete
- **MISSING** - no relevant content present

### Always-Ask Sections

Ask if PARTIAL or MISSING. Do not default silently.

    Section 2: Market & Avatar
    Section 3: Market Strength
    Section 5: Dream Outcome
    Section 7: Problem Map
    Section 9: Delivery Capability
    Section 11: Price & Money Model
    Section 12: Risk Reversal / Guarantee
    Section 15: Proof & Compliance

### Defaultable Sections

Generate from context if MISSING, and label the generated content.

    Section 1: Executive Summary
      -> derive after the offer is built
      -> label: (generated - verify)

    Section 4: Commodity Baseline
      -> infer from likely alternatives and current category
      -> label: (inferred - verify competitors)

    Section 6: Value Equation
      -> analyze from avatar, pain, outcome, proof, time, and effort
      -> label: (diagnostic - verify with customer data)

    Section 8: Solution Map
      -> convert problems into solution promises
      -> label: (generated - verify)

    Section 10: Value Stack & Bonuses
      -> propose from delivery vehicles
      -> label: (proposed - verify fulfillment)

    Section 13: Scarcity & Urgency
      -> propose only if a truthful basis exists; otherwise write "None yet"
      -> label: (ethical basis required)

    Section 14: Offer Name & Positioning
      -> generate candidates after the offer is built
      -> label: (test candidates)

    Section 16: Success Metrics & Next Test
      -> propose based on business model and channel
      -> label: (proposed - verify)

Proceed to Phase 3 with the list of missing or partial Always-Ask sections.

---

## Phase 3: Gap-Fill

Ask one targeted question for each missing or partial Always-Ask section. Ask in
this order:

1. Market & Avatar
2. Market Strength
3. Dream Outcome
4. Problem Map
5. Delivery Capability
6. Price & Money Model
7. Risk Reversal / Guarantee
8. Proof & Compliance

Use these questions, adapting lightly to the context:

- **Market & Avatar:** "Who exactly is this for, and who is it not for? Name the
  narrowest profitable niche you can serve."
- **Market Strength:** "How painful is the problem, can this audience pay, where
  can you target them, and is the niche growing, stable, or shrinking?"
- **Dream Outcome:** "What end state do they desperately want? Describe the
  result, status gain, emotional win, and time horizon in the customer's words."
- **Problem Map:** "What gets in their way before, during, and after trying to
  get this result? Include practical obstacles, fears, failed alternatives, and
  reasons they think it will not work for them."
- **Delivery Capability:** "What can you actually deliver now? Include format,
  team/time required, capacity, fulfillment cost, and what you refuse or cannot
  do."
- **Price & Money Model:** "What do you charge now, what range feels viable, and
  could payment terms, performance pricing, deposits, or tiers apply?"
- **Risk Reversal / Guarantee:** "What risk can you truthfully reverse? What
  result, milestone, service extension, credit, refund, or performance condition
  could you stand behind?"
- **Proof & Compliance:** "What proof can be claimed truthfully? Include case
  studies, metrics, founder credibility, demos, audits, screenshots, or say
  'none yet'. Are there compliance constraints?"

### Market Special Rule

If the avatar is "everyone", "small businesses", "people who want X", or another
vague segment, ask one follow-up:

"Pick one narrower segment with the most pain, money, targetability, and growth.
For example: not 'business owners', but 'multi-location med spas doing $1M-$5M
who need show-rate improvement.'"

Accept the second answer. If it is still vague, mark the market `(weak - niche
before serious launch)`.

### Proof Special Rule

If proof is absent, do not block the skill. Mark proof as `(weak - proof plan
required)` and constrain the offer to softer claims, beta positioning, founder
credibility, process proof, demo proof, or risk reversal that does not fabricate
outcomes.

STOP. Do not proceed until all Always-Ask sections are filled or the user
explicitly authorizes assumptions.

---

## Phase 4: Market And Price Validation

Read `references/offer-framework.md`, then score the market before building the
offer:

- Pain
- Purchasing power
- Targetability
- Growth

Decision rules:

- If Pain or Purchasing Power is 1-2, warn that offer strength may not rescue the
  market. Ask whether to pivot or continue. STOP if the user wants to pivot.
- If Targetability is 1-2, add a channel discovery task to the Test Plan.
- If Growth is 1-2, recommend a related or adjacent niche if possible.
- If the market is normal or strong, proceed.

Proceed to Phase 5.

---

## Phase 5: Value Equation

Using `references/offer-framework.md`, diagnose and improve the four value
drivers:

1. Dream Outcome - increase
2. Perceived Likelihood - increase
3. Time Delay - decrease
4. Effort & Sacrifice - decrease

For each driver, write:

1. Current friction
2. Offer lever to improve it
3. Evidence or asset needed
4. Rating after improvement

Proceed to Phase 6.

---

## Phase 6: Problem-To-Solution Map

List the customer journey in sequence:

1. Before they start
2. At purchase/commitment
3. Onboarding
4. Doing the work
5. Getting the first win
6. Maintaining the result
7. What they need next

For each stage, list obstacles using the value drivers. Convert each obstacle
into a solution promise. Do not stop at generic objections. The stronger the
problem map, the stronger the offer.

Proceed to Phase 7.

---

## Phase 7: Delivery Vehicle Brainstorm

Using `references/offer-framework.md`, brainstorm delivery vehicles across:

- Personal attention
- Customer effort
- Medium
- Timing
- Response speed
- Leverage tests

Keep divergent thinking open. Include unscalable ideas if they could create cash
flow, proof, or insight early. Proceed to Phase 8.

---

## Phase 8: Trim And Stack

Rank delivery vehicles by prospect value, fulfillment cost, proof impact, and
operational risk. Drop low-value items. Keep low-cost/high-value assets and
selected high-cost/high-value items that justify premium pricing or close major
objections.

Assemble:

1. Core offer
2. Onboarding and fast win
3. Named bonuses
4. Support/accountability layer
5. Guarantee conditions
6. Capacity or cohort constraints

Proceed to Phase 9.

---

## Phase 9: Price And Money Model

Recommend a money model that fits value, risk, cash flow, and fulfillment. Output:

1. Floor price
2. Recommended price
3. Stretch price
4. Payment terms
5. What must improve before charging more, if confidence is low

Proceed to Phase 10.

---

## Phase 10: Offer Enhancers

Using `references/offer-framework.md`, enhance the offer with truthful:

- Scarcity
- Urgency
- Bonuses
- Guarantee or anti-guarantee
- Naming using M-A-G-I-C components

Every enhancer must have an ethical basis. If the basis is missing, write "None
yet" and add an Open Question or proof/capacity task.

Proceed to Phase 11.

---

## Phase 11: Write OFFER_BLUEPRINT.md

Read `references/output-schemas.md`.

Call `FILE_WRITE_GUARD("OFFER_BLUEPRINT.md")`.

Write `OFFER_BLUEPRINT.md` using the exact schema. Fill every section. No section
may remain empty. If information is unknown, label it as an assumption, open
question, or proof gap.

Report: "OFFER_BLUEPRINT.md written. N/16 sections extracted, M filled via Q&A,
K generated as assumptions or proposals."

---

## Phase 12: Generate OFFER_COPY_ASSETS.md

Use the `OFFER_BLUEPRINT.md` content already in context. Do not redesign the
offer unless validation fails.

Read `references/output-schemas.md`.

Generate:

1. Positioning one-liner
2. Primary promise
3. Top 3 offer names
4. 10 hooks/headlines
5. Value stack copy
6. Bonus copy
7. Guarantee copy
8. Scarcity and urgency copy
9. Objection handling
10. Sales call skeleton
11. Landing page skeleton
12. First test plan
13. Compliance notes

Call `FILE_WRITE_GUARD("OFFER_COPY_ASSETS.md")`.

Write `OFFER_COPY_ASSETS.md` using the exact schema.

Report: "OFFER_COPY_ASSETS.md written. Offer assets ready for testing."

---

## Phase 13: Validate

Before final response, validate both files:

1. Avatar is specific and not "everyone."
2. Market verdict includes pain, purchasing power, targetability, and growth.
3. Dream outcome is an end state, not a feature list.
4. All four value drivers have concrete levers.
5. Problem map includes at least 10 obstacles, or is labeled weak with a follow-up
   research task.
6. Solution map answers the obstacles, not just generic objections.
7. Delivery stack distinguishes core deliverables from bonuses.
8. Price is justified by value and economics, not only competitor averages.
9. Scarcity and urgency have truthful sources or are omitted.
10. Guarantee has an "or what" or a clear anti-guarantee reason.
11. No proof, result, capacity, or compliance claim is fabricated.
12. Offer names identify avatar, goal, and/or mechanism clearly.
13. Test plan includes audience, channel, CTA, success metric, and iteration rule.

Fix any failure if possible. If the failure requires user input, add it to Open
Questions and say what must be verified before launch.
