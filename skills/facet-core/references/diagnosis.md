# Diagnosis

Every default answer states the result before explaining it. If a material break survives the scope check, name what kind of problem it is. If nothing breaks inside scope, state that the promise held with equal force.

## Categories

Choose exactly one.

| Category | ID | Assign when |
|---|---|---|
| Messaging | `messaging` | The wording claims more, or more broadly, than the product does. The product already does the narrower thing well. |
| Product | `product` | The feature exists, but the default behavior or the core logic does not carry the promise out. |
| UX | `ux` | The logic is right, but people do not reach it, notice it, or understand it. |
| Policy | `policy` | Rules, eligibility, or terms narrow the promise. |
| Operations | `operations` | Staffing, turnaround, or support quality cannot keep up with the promise. |
| Measurement | `measurement` | The company does not measure the outcome it promised, or measures something else. |
| Connection | `connection` | Each area works on its own, and the promise breaks between them. |
| Not determinable | `not-determinable` | Public evidence cannot separate the areas. |

Reader-facing text uses the category name, localized. Records use the ID.

Rules:

- One category. If two fit, take the one the user meets first.
- `Connection` requires evidence that both areas work independently. Without it, name the weaker area instead.
- `Not determinable` is a real answer, not a fallback. Use it when the evidence genuinely cannot separate areas, never to avoid committing.

These categories apply only after a material break survives. `Held within scope` is an outcome, not a problem category.

## Finding nothing is a finding

An audit that must produce a break will invent one. The most common way to invent one is to judge wording against a surface it never addressed - a design brief against product naming, a launch claim against support, a market-specific promise against another market.

Before naming any break, confirm that the surface you are judging is one the wording actually governs. If it is not, the problem you can see belongs to a different promise, and this one still has to be judged on its own evidence.

## When the promise held

Say so in the title, with the same force used for a break. `지켜졌다` and `holds` are declarative. Do not soften a clean result into faint praise.

The answer under the title is one or two paragraphs that state the judgment and the observations that make it believable. Its shape is in `references/output-contract.md`, under `When nothing breaks`. These are evidence, not causal hypotheses about a failure that did not occur.

## Promises with two dimensions

Some wording claims a capability and an outcome in the same sentence. `Connect everything local, and wake the hidden value of a neighborhood` claims a connection and claims what the connection produces. The capability can be verified while the outcome cannot.

- Judge by dimension only when the wording itself carries both. Do not manufacture a second dimension to hedge.
- A verified capability is not a verified outcome, and an unmeasured outcome does not withdraw the capability.
- When the outcome cannot be measured, say so beside the claim it qualifies and keep one verdict. An unmeasured half that is essential to the promise changes the verdict instead.
- Name the evidence that would settle the unmeasured half, so the reader knows what to go get.

Give the verdict on the dimension the wording is mainly making a claim about, and name the dimension it does not cover in the verdict line itself.

## Adjacent promises

A problem visible outside the audited scope is not this promise's problem. A held answer keeps it in the record. In a break, when one is visible:

- name the layer;
- name the wording that governs it, if the company has published one;
- say that judging it requires a separate audit;
- pass no verdict on it here.

Naming an adjacent promise is orientation. Judging it in passing is the scope error this section exists to prevent.

## The material-break block

When a material break survives, the section opens with the diagnosis, then three noun phrases:

```markdown
> **Diagnosis: this is a product problem, not a messaging problem.**

- **Main problem location:** <the point in the product that has to change>
- **Where the connection breaks:** <function A> ↔ <function B>
- **Also visible:** <a second problem the evidence exposed, if any>
```

`Also visible` is optional. Drop the line rather than filling it.

## Positioning dimension

Positioning is not a category. When a break affects who the product is for, what kind of product it is, or a claimed difference, add the optional `positioning_dimension` tag described in `references/positioning.md`. The category still decides the diagnosis. A promise that held carries no tag.

## Location, not prescription

Name where the problem sits. Do not say what to build.

- Allowed: `the default behavior of the recommendation feed`
- Not allowed: `change the default to a chronological feed`

The reader decides what to do. The audit decides where to look.

## Naming the functions

Use the names the company itself uses in public for those functions. If TikTok publicly describes trust and safety and a recommendation system, write `Trust & Safety ↔ Recommendation`.

What is forbidden is a claim, not a vocabulary:

- Do not assert that teams do not coordinate, that a department decided something, or that anyone is responsible.
- Do not name individuals.
- What public evidence supports is that two functions move separately in the finished product. Write that, and stop there.

## No evasion in a break diagnosis

- The diagnosis is one declarative sentence, twenty words or fewer.
- No conditional clauses in it. No `may`, `appears`, or `is consistent with`.
- Hedged verbs belong in the causal section only, and only for causes.
- The three lines are noun phrases. Not sentences.

## The closing hypothesis for a break

The causal section ends with one quoted sentence that states the surviving explanation in full.

```markdown
> **<The company implements X as A rather than B.>**
```

State it. Then, in one plain sentence, separate what public evidence establishes from what it does not. That sentence is a boundary, not a retreat: it says what is known, not that nothing is.
