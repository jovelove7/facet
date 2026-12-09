# Facet

[![Release](https://img.shields.io/github/v/release/jovelove7/facet)](https://github.com/jovelove7/facet/releases/latest)
[![Validate](https://github.com/jovelove7/facet/actions/workflows/validate.yml/badge.svg)](https://github.com/jovelove7/facet/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | [한국어](README.ko.md)

**Facet verifies whether a brand's promise holds in the customer experience and identifies the first point of divergence when it does not.**

Facet is an Agent Skill that tests a company's published promise against evidence from the customer experience. It traces the promise across marketing, the product, the default user experience (UX), and observed outcomes, and reports a verdict with supporting sources.

Facet runs in Claude Code, Codex, and other Agent Skills clients.

## Typical applications

- Customers report that they cannot identify what differentiates the product.
- Advertising claims have not been tested against the product itself.
- Users do not perceive the benefit of a released feature.
- A competitor's stated strength needs independent verification.
- Brand, marketing, product, and UX are inconsistent, and the point of origin is unclear.
- Customer interviews are planned, and the first questions are not yet defined.

## Accepted inputs

A company name is sufficient.

```text
$facet-core Toss
```

A web page or an advertisement can also serve as input.

```text
$facet-core Check whether this landing page creates the same expectation as the product
```

A problem symptom can also serve as input, even when no specific claim has been identified.

```text
$facet-core Customers say they cannot tell what makes us different. Find where the problem is
```

In each case Facet identifies the claim under audit and its source before reporting the result.

## Audit example

### TikTok · a verified break

> **The product-level break occurs between Trust & Safety and Recommendation, in the recommendation feed's default behavior.**

TikTok's safety message is supported by protective features. The break occurs between Trust & Safety and the recommendation product, where those features do not constrain the feed's default behavior.

```text
"Serious about Safety"
        ↓ holds
content removal · screen-time limits · Family Pairing
        ↓ breaks here
how the recommendation feed chooses and continues the next video
        ↓
infinite scroll · autoplay · personalized recommendation
```

**Why it may be this way**

Three factors appear to contribute: the controls are hard to discover, they require setup, and they are easy to dismiss. The safety features can pause viewing or prompt users to manage limits, while the recommendation feed continues to select videos based on viewing behavior. Public evidence does not establish how strongly wellbeing measures constrain video selection.

[Read the complete TikTok audit in English](examples/tiktok-safety-priority.en.md) · [한국어 전체 감사 보기](examples/tiktok-safety-priority.md)

### Excerpt from the returned answer

The following excerpt is abridged from Facet's TikTok audit.

> **Diagnosis: this is a product problem, not a messaging problem.**

- **Main problem location:** the recommendation feed's defaults and its screen-time controls
- **Where the connection breaks:** Trust & Safety ↔ Recommendation
- **Also visible:** feature launches and removal counts ↔ measurement of actual protection

**Where the message travels**

| Connection | What is actually there |
|---|---|
| Message → safety features | Content removal, teen defaults, and Family Pairing genuinely exist |
| Safety features → actual use | Stronger protection requires a parent to know about it, link an account, and set it up |
| Default UX → actual protection | The prompt can be passed, and the same recommendation feed resumes after it |

**What the product shows**

Accounts under 18 have a 60-minute daily limit by default. When someone under 16 opens TikTok after 10pm, the For You feed is interrupted by a full-screen prompt. Raising the level of protection requires a parent to link accounts and adjust the settings themselves. In February 2024, accounts with Family Pairing active came to 4-5% of TikTok's UK teen monthly users. [TikTok teen protections](https://newsroom.tiktok.com/new-ways-we-are-supporting-parents-and-helping-teens-build-balanced-digital-habits?lang=en) · [Ofcom](https://www.ofcom.org.uk/online-safety/protecting-children/how-tiktok-snap-twitch-protect-children-from-harmful-videos)

**Why it may be this way**

**Known but rarely switched on.** Family Pairing was active on 4-5% of UK teen accounts as of February 2024.

**Setup burden.** Stronger protection requires a parent to create an account, link it to the teen's, and set the limits by hand.

**A default prompt that is easy to pass.** At the limit, entering a passcode the user set themselves returns them to the feed, and the limit itself can be switched off.

> **TikTok built safety as protective features that users and parents operate around the feed, rather than as a rule that constrains the feed itself.**

The full audit provides a source for each claim, along with the audit date and verification scope.

## Install

Facet Core is a standard Agent Skill directory. Copy it into your client's personal skills folder.

### Claude Code

```bash
git clone https://github.com/jovelove7/facet.git
cp -R facet/skills/facet-core ~/.claude/skills/facet-core
```

The skill is available as `facet-core`. Restart Claude Code if it does not appear immediately.

### Codex

```bash
git clone https://github.com/jovelove7/facet.git
cp -R facet/skills/facet-core ~/.codex/skills/facet-core
```

Restart Codex if the skill does not appear immediately, then invoke it with `$facet-core`.

### From a release

Download the latest package from [Releases](https://github.com/jovelove7/facet/releases/latest), then unpack it into your client's skills directory.

```bash
unzip facet-core-v0.8.0.zip -d ~/.claude/skills/   # or ~/.codex/skills/
```

Every release publishes a SHA-256 checksum next to the package.

### Other Agent Skills clients

Use the `skills/facet-core` directory as the skill package. `SKILL.md` is the entry point, and files in `references/` are loaded only when needed.

## Scope and direction

A company controls how it describes itself. How customers, the product experience, search results, and AI systems then represent the company is a separate matter, and one the company rarely observes directly.

```text
what the company believes it is
    -> what the company says
    -> what the product makes people experience
    -> how search and AI classify it
    -> what the market remembers
```

The question is whether market perceptions reflect the company's intended positioning.

**Current scope.** Facet Core tests whether a company's stated promise is supported by its own product experience. It identifies, with evidence, where that promise holds or changes. Since v0.7.0, this scope includes stated positioning: the intended audience, the product category, and the claimed differentiation. Search and AI classifications remain outside Core.

**Planned extensions.** Later versions would examine how search results classify a company and how AI systems describe and recommend it. Neither is available yet. A competitor's claimed strength can already be evaluated through a single-company audit of that claim.

## Pre-launch verification

In products built quickly, copy and product are often produced separately and never compared, so published claims can diverge from the implemented product:

- The headline makes claims the feature does not support.
- The finished product no longer matches the initial positioning.
- The feature list, pricing, and terms of service make inconsistent promises.
- Figures and testimonials added for credibility lack supporting evidence.
- The benefit that attracted the user is absent after onboarding or payment.
- Different pages describe the same product in different terms.

A pre-launch audit can be requested as follows.

```text
$facet-core I built this. Check whether the hero copy is true of the actual product
https://example.com
```

```text
$facet-core Check whether the homepage, the working features, the pricing, and the terms of service all say the same thing
```

When no promise is specified, Facet states the page's central claim and evaluates it against relevant evidence from onboarding, the core feature, outputs, pricing, and terms.

Facet does not rewrite copy. It determines which existing claims the evidence supports, providing a basis for revision.

**Website audits require a client with web access.** Facet evaluates only evidence it can access. Without web access, its analysis is limited to material supplied in the conversation.

## Initial handling by input type

| Input | Example | Initial step |
|---|---|---|
| A company name | `$facet-core Toss` | Identifies the central promise in the company's current published material and explains the selection |
| Exact wording | `$facet-core Check whether OpenAI's "one system, one identity" holds in the product experience` | Defines what the wording promises, then checks it against the relevant experience |
| A page, ad, deck, or screen | `$facet-core Check whether this landing page creates the same expectation as the product` | Extracts the core claim and compares it with the product experience |
| A problem symptom | `$facet-core Customers say they cannot tell what makes us different. Find where the problem is` | Uses the symptom to identify the company's published promise before auditing it |

A symptom directs the search. It is never treated as the company's promise. If no published promise covering the reported experience can be established from the reviewed material, Facet reports that limit without claiming that the company never made such a promise.

When several propositions are equally central and the choice would materially change the result, Facet asks which one to audit. When material evidence is inaccessible, it requests no more than two items, in two lines or fewer.

## How Facet verifies

| Step | Verification activity |
|---|---|
| 1. Establish the promise | Confirms the company's published wording and the scope it actually governs |
| 2. Trace the experience | Examines the relevant relationships among marketing, product, default UX, and observed outcomes |
| 3. Test the evidence | Determines whether the promise holds, breaks, or cannot yet be established |

## Questions addressed

| Use case | Question |
|---|---|
| Launch claim | How far does the actual product experience support this claim? |
| Positioning | Does the product reflect the audience, category, and differentiation the company states? |
| Product experience | Does the mismatch begin in messaging, product, or UX? |
| Customer complaints | Which published promise does a recurring complaint conflict with? |
| Trust and safety | Does the feature shape the default experience and the actual outcome? |
| Sales promise | Does the promise hold through implementation and operation? |

## Outputs

| Output | Content |
|---|---|
| A one-line verdict | Whether the promise holds and, if not, where it first breaks |
| A point of failure, when a break is established | The product behavior or customer touchpoint where the mismatch first appears |
| What remains unknown | What cannot be established from the available evidence |
| The next verification question | What to investigate in interviews or internal data |
| Evidence that could change the verdict, on request | What could disprove or strengthen the current hypothesis |

Facet does not prescribe a solution or approve a claim for use. It identifies what the evidence supports and what requires further verification.

![How Facet works](assets/facet-use-map-en.png)

## [What's new in v0.8.0](https://github.com/jovelove7/facet/releases/latest)

- **A promise that holds receives a shorter answer.** Facet states the verdict as the title and follows it with one or two paragraphs that combine the judgment with the observations and their sources. The five-section structure remains for a break or a result that cannot yet be determined.
- **The message path is optional for a promise that holds.** It follows the paragraphs only when several connections need explanation.
- **Adjacent observations remain in the audit record.** A held answer no longer includes a separate-consideration block. An adjacent question appears only when the reader asks about it.

## What Facet Core returns

A promise that held is answered with the verdict as a level-two title (`## `), followed by one or two paragraphs that combine the judgment with the observations and their sources. A message path may follow the paragraphs when the connections need explanation.

A break, or a result that cannot yet be determined, is answered with a verdict title followed by five sections in a fixed order:

1. `Where the message travels` describes the connections between the promise and the observed experience.
2. `What the company says` identifies the published claim and its scope.
3. `What the product shows` presents concrete product or service observations.
4. `Where it changes` states the diagnosis, or explains why the evidence does not permit one.
5. `Why it may be this way` presents the best-supported explanation or identifies what remains unknown.

Facet answers in the language of the request. In Korean the section labels are `메시지 이동 경로`, `회사가 하는 말`, `제품에서 보이는 것`, `어디서 틀어지나`, and `왜 그런 것으로 보이나`.

The evidence chain, competing explanations, unresolved questions, and the evidence that would change the verdict are available on request.

## Boundaries

Facet reports what the evidence supports. It does not rank companies, recommend vendors, prescribe solutions, or infer relationships among internal teams or individuals.

When asked to approve advertising wording, Facet conducts an evidence audit. The audit reports:

- claims supported by product evidence
- claims that hold only under a stated condition
- claims unsupported by the public evidence reviewed
- claims inconsistent with the observed experience

Facet does not approve the wording, rewrite it, or assess its legal defensibility.

## Verification principles

- Test a promise only against evidence within its scope.
- A promise that holds is a valid result. Do not report a break unsupported by the evidence.
- Treat a capability as evidence of capability, not automatic proof of priority, effectiveness, or outcome.
- Observe brand, marketing, product, UX, policy, support, outcomes, and independent evidence separately before determining whether the promise holds.
- Compare the same claim dimensions and record the evidence's product, market, audience, geography, and time scope.
- Treat missing evidence as uncertainty or omission, not contradiction.
- For a material break, generate a constraint hypothesis and a choice hypothesis, then test both.
- Examine the user journey before inferring that structural divisions fragment the experience.
- Locate the problem without prescribing a solution.
- Use the company's public wording for its functions and make no claim about its teams or people.
- Let the strength of the evidence determine the verb. Do not display a confidence label.
- Omit internal scoring, and keep the reasoning that connects the observations to the verdict.

## Reference Engine

The Reference Engine implements part of Facet's verification method. It checks the audit record's structure and whether every evidence item cited by the verdict is within the promise's scope. It does not determine whether the evidence was interpreted correctly or whether the verdict is true.

```bash
pip install "facet-reference-engine @ git+https://github.com/jovelove7/facet.git@v0.8.0"
facet check audit.json
```

For the same record and pinned engine version, `facet check` produces byte-identical JSON containing the engine version. Exit code `0` means the record is valid and passes the implemented scope checks, `1` means at least one check rejected it, and `2` means the record could not be read.

Example records are available in [`tests/engine/fixtures/`](tests/engine/fixtures/).

## Worked examples

The repository includes unedited answers with their sources, run dates, and audit scope.

- **OpenAI · a promise that held.** OpenAI achieved the visual integration specified in the "one system, one identity" design brief. [English](examples/openai-one-system-one-identity.en.md) · [한국어](examples/openai-one-system-one-identity.md)
- **TikTok · a verified break.** TikTok implements protective features consistent with "Serious about Safety", but those features do not constrain the recommendation feed's default behavior. [English](examples/tiktok-safety-priority.en.md) · [한국어](examples/tiktok-safety-priority.md)

## Repository layout

```text
facet/
├── skills/facet-core/
│   ├── SKILL.md                        # rules and workflow
│   ├── VERSION                         # method version
│   ├── agents/openai.yaml
│   └── references/
│       ├── entry-points.md             # company, wording, material, symptom
│       ├── evidence-protocol.md        # source order and scope
│       ├── relationship-rubric.md      # preserved, compressed, divergent, unknown
│       ├── capability-to-protection.md # safety and priority checks
│       ├── hypothesis-protocol.md      # constraint and choice hypotheses
│       ├── diagnosis.md                # problem categories and held verdicts
│       ├── positioning.md              # audience, category, differentiation
│       └── output-contract.md          # fixed order and localized labels
├── engine/                             # Reference Engine: scope gate and `facet check` CLI
├── pyproject.toml                      # facet-reference-engine package
├── README.ko.md                        # Korean version of the front half
├── examples/                           # unedited, sourced audit results
├── tests/                              # regression prompts and invariants
├── scripts/check_skill.py              # structural and output-contract checks
├── CONTRIBUTING.md
└── LICENSE
```

## Validate

Validate the skill package and the output contract:

```bash
python3 scripts/check_skill.py
```

Run the Reference Engine tests:

```bash
python3 -m unittest discover -s tests/engine
```

The regression suite checks the method and the output contract. It does not prescribe the conclusion of any audit.

## Corrections

Examples are dated assessments based on the evidence available at the time of the audit. Errors and subsequent evidence can be reported in an issue with a dated source.

## License

[MIT](LICENSE)

The MIT License covers the repository's code and documentation. It does not grant permission to use the Facet name, logo, or "Positioning audited by Facet" badge to imply endorsement or an official Facet audit.
