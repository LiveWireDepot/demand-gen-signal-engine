# Demand Gen Signal Engine

**Which accounts fit, and which have a reason to act now?**

I built a research workflow that keeps those two judgments visible. It turns dated evidence into account cards that explain what changed, why it matters to a particular offer, and what a reviewer should verify before acting.

[Walk through three fictional accounts](#walkthrough) · [See how the engine works](#how-it-works) · [Read the measurement plan](#how-id-measure-it)

**[Watch the Signal Engine walkthrough (1:15)](Signal-Engine-Remotion.mp4)**

## Walkthrough

Assume you market scheduling software to multisite service businesses. Your team can review only a few accounts this week. All account names, excerpts, and dates below are fictional. Open each card to see the decision and the evidence behind it.

| Account | What turned up | Reviewer decision |
| --- | --- | --- |
| Northline Field Services | The company announces three new branches this quarter | **Prioritize** |
| Juniper Route Services | A trade brief reports an expansion by a similarly named company | **Hold** |
| Alder Service Group | A registry confirms an in-market business with multiple locations | **Fit only** |

<details open>
<summary><strong>Prioritize · Northline Field Services</strong></summary>

**Evidence** · Company announcement, Oct 14, 2026. “Three additional branches will open this quarter.”

**Why now** · The expansion gives the team a reason to ask how the company will schedule work across locations. The announcement establishes the expansion. Scheduling pain and purchase intent are still hypotheses.

**Next step** · Review the branch launch timeline and validate the likely owner of scheduling operations.

</details>

<details>
<summary><strong>Hold · Juniper Route Services</strong></summary>

**Evidence** · Trade brief, Oct 19, 2026. It names “Juniper Route” but gives no address or other identifier that ties the expansion to this account.

**What’s missing** · The account match. Reposts of the same brief add no independent evidence.

**Next step** · Look for a company announcement or another source that identifies the legal entity and location.

</details>

<details>
<summary><strong>Fit only · Alder Service Group</strong></summary>

**Evidence** · Registry entry reviewed Oct 22, 2026. It confirms the company and its locations. The record shows no recent change relevant to the offer.

**Next step** · Keep the account in the target universe and revisit when a relevant event is documented.

</details>

## How it works

```mermaid
flowchart TD
    A[Account and dated source] --> B[Verify identity and assess fit]
    B --> C{Relevant event supported by evidence?}
    C -->|Yes| D[Prioritize for review]
    C -->|Unclear| E[Hold for verification]
    C -->|No, but account fits| F[Keep in target universe]
```

- **Keep the proof with the claim.** Record the source, event date, quoted evidence, and what a reviewer can reasonably infer from it.
- **Record why an account was held.** A reviewer can revisit the decision when new evidence comes in. Saved inputs and decisions support a reproducible rebuild of the research workspace.
- **Reuse the workflow across markets.** Market and offer profiles define account fit and relevant events. The core evidence and review process carries across profiles.

I owned the demand-gen workflow design, evidence rules, and review decisions. I used AI-assisted development to build and iterate on the prototype. The underlying engine was exercised end to end. This portfolio walkthrough illustrates its decisions with fictional accounts. The client implementation and research records are private.

## How I’d measure it

At the same review budget, compare a fit-only queue with a queue ranked by fit plus verified signals. Ask reviewers who don’t know which queue each account came from to score the top accounts for relevance and a credible reason to act. Track review time and unsupported claims alongside acceptance rate. If the pilot supports a live comparison, keep the offer and outreach cadence consistent and measure qualified meetings per account worked. This is a proposed evaluation. Pipeline lift remains unmeasured here.

## More work

- [GTM Index](https://github.com/LiveWireDepot/gtm-index-case-study) · An evaluation of model accuracy and cost on account-signal classification.
- [Live Wire Listing Studio](https://github.com/LiveWireDepot/live-wire-listing-studio) · An AI-assisted workflow used to publish and reconcile live eBay listings.
