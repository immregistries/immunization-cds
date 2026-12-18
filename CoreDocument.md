<!--
GENERATED FILE. DO NOT EDIT DIRECTLY.

The authoritative source is in content/. Regenerate this reading copy with:
    python process/tools/build_core_markdown.py --assembly ImmunizationCDS.qmd
-->

# Immunization CDS (ImmDS + HALO)

*Working Proposal for Community Discussion — Not a Standard or Final Decision*

> This is a generated reading copy for GitHub. For review and editing, use the
> [canonical section files](content/README.md).

---

# Executive Summary

> **Version 0.6.0: working preview for community reaction.**
>
> This is a working draft, not a standard, approved specification, ballot
> artifact, or clinical guidance. It gathers in one place what the Immunization
> CDS (ImmDS + HALO) work has proposed and discussed so far, so the community can
> correct it. It is unfinished. Disagreements and open questions are left visible
> on purpose, in [Working Decisions](content/90-working-decisions.md#working-decisions).
>
> Corrections are welcome as comments on the published page, as GitHub issues,
> or in the
> [topic 1 meetings](https://informatics.immregistries.org/hub/es/topic/1).

Immunization clinical decision support (CDS) engines evaluate a patient's
immunization history and recommend the vaccinations due now or later. Many
engines run as independent services that receive patient information and
return evaluations and recommendations. They perform similar functions but use
different proprietary interfaces. That raises integration costs, makes it hard
to switch engines, and makes testing and validation harder.

Immunization CDS (ImmDS + HALO) defines **one common service interface for
immunization CDS engines**. It standardizes the exchange between a system that
requests immunization decision support and the engine that provides it. It does
**not** standardize clinical decision logic, vaccination schedules, or
forecasting methods.

The name joins the original Immunization Decision Support Forecast (ImmDS)
interface with HALO, short for **H**ealth, **A**ge, **L**ifestyle,
**O**ccupation, and other factors. HALO is implemented as
[Contextual Conditions](https://immregistries.github.io/contextual-conditions/latest/),
the subject of [topic 7](https://informatics.immregistries.org/hub/es/topic/7):
neutral, coded facts about a patient's circumstances that the requesting system
supplies and the engine may use.

Each response names the Knowledge Base the engine applied and reports which
submitted conditions it used. A proposal from the team behind the ICE engine
covers reporting how conditions changed a result, such as a contraindication
or a risk-based indication. A Knowledge Base sets what both sides must
support: the engine must be able to run it, and the requesting system must
send what it understands. Version 0.6.0 adds that dose evaluation says whether
a dose counts toward the current recommendation, not whether it was given
correctly, and that a past forecast date is not evidence of when a patient
could have been vaccinated.

---

# What changed in v0.6.0

- [Out of scope](#out-of-scope): Added an item: judging whether past doses were given correctly. From comments on dose evaluation. *(feedback wanted)*
- [Contextual Conditions in the request](#contextual-conditions-in-the-request): Added that support for a condition can be partial, by target disease or by use. From comments on Contextual Conditions. *(feedback wanted)*
- [Guidance and its implementation are not traced](#guidance-and-its-implementation-are-not-traced): New section explaining how OQ-22 was resolved: a Knowledge Base is the final configured version, and intermediate stages are not represented. From comments on OQ-22. *(feedback wanted)*
- [Knowledge Base requirements](#knowledge-base-requirements): Reworded to explain the mechanism: discovery lists Knowledge Bases and lets a system retrieve details about each, some standardized and some specific to the engine. From comments on Knowledge Base requirements. *(feedback wanted)*
- [Capability discovery](#capability-discovery): Historical vaccine codes are no longer called "not a valid vaccine"; Contextual Conditions can be described as supported for some target diseases or uses. From comments on capability discovery. *(feedback wanted)*
- [Tiers of standardization](#tiers-of-standardization): New paragraph: the interface defines how elements are sent; which ones to implement is the implementer's decision. From comments on OQ-29. *(feedback wanted)*
- [Forecast status and reason](#forecast-status-and-reason): Added that Conditional remains relevant when no patient-specific conditions are reported. From comments on forecast status. *(feedback wanted)*
- [Recommendation category](#recommendation-category): The category now reflects the Guidance Source's intent rather than being passed on unchanged, since turning guidance into rules can need interpretation. From comments on recommendation category. *(feedback wanted)*
- [More than one recommendation for a target disease](#more-than-one-recommendation-for-a-target-disease): Added the two ways several recommendations can relate: both apply, or alternative pathways. From comments on this section. *(feedback wanted)*
- [How Contextual Conditions affect a result](#how-contextual-conditions-affect-a-result): New paragraph: most often a submitted condition has no effect on a given target disease. From comments on this section. *(feedback wanted)*
- [How Contextual Conditions affect a result](#how-contextual-conditions-affect-a-result): New paragraph and WD-25: either the earliest date the Knowledge Base allows or the assessment date is acceptable, and a past date should not be over-interpreted. From comments on forecast dates. *(feedback wanted)*
- [How Contextual Conditions affect a result](#how-contextual-conditions-affect-a-result): New paragraph and WD-26: dose evaluation says whether a dose counts toward the current recommendation, not whether it was given correctly. From comments on dose evaluation. *(feedback wanted)*
- [Working decisions](#working-decisions): New WD-25 (forecast dates are not over-interpreted) and WD-26 (evaluation counts doses toward current recommendations, not past practice). From web guide comments. *(feedback wanted)*
- [Open questions](#open-questions): OQ-14 and OQ-28 split, adding OQ-32 and OQ-33; OQ-16, OQ-24, OQ-29 reworded to the group's question; OQ-17 linked; OQ-27 notes ICE; new OQ-31. From web guide comments. *(feedback wanted)*
- [Resolved questions](#resolved-questions): Resolved questions moved here from Open questions, keeping their IDs. From web guide comments. *(feedback wanted)*

---

# Scope

This Topic Reference defines one common service interface between systems that
request immunization decision support and the engines that provide it.

## In scope {#in-scope}

- The stateless request and response between a requesting system and a CDS
  engine: assessment date, patient, immunization history, and Contextual
  Conditions in; dose evaluations and recommendations out.
- **Communicating Contextual Conditions** in the request, and how an engine
  **indicates support** for them, both in advance and in each response.
- Identifying the [Knowledge Base](content/02-knowledge-bases-and-capabilities.md#knowledge-bases)
  an engine applied, and the guidance behind each recommendation.
- How evaluations and recommendations are expressed: target disease, forecast
  status and reason, recommendation category, series, season, and similar
  elements.
- How a result reports the Contextual Conditions that affected it and what
  they led to, such as a contraindication or a risk-based indication.
- Identifying the CDS engine itself, separately from its Knowledge Base, and
  capability discovery: asking an engine what it supports before any patient
  data is sent.
- A FHIR R6 representation, with the changes to FHIR resources it needs, plus
  examples, terminology guidance, and support for testing.

## Out of scope {#out-of-scope}

> **Changed in v0.6.0, feedback wanted:** Added an item: judging whether past doses were given correctly. From comments on dose evaluation.

<!-- CONFIRM: Items marked "(not covered by any current topic)" were added
to meet the new Scope rule; confirm that no InteropHub topic covers each. -->

- Clinical decision logic, vaccination schedules, forecasting methods, and how
  an engine computes its results (not covered by any current topic).
- What a Knowledge Base contains, how it is structured, and how it differs
  from published guidance; and whether a Guidance Source is authoritative
  (not covered by any current topic; see
  [What a Knowledge Base is](content/02-knowledge-bases-and-capabilities.md#knowledge-base-concept)).
- How Contextual Conditions are collected, inferred, maintained, or governed,
  and how an engine uses them. What a Contextual Condition *is* belongs to
  [topic 7](https://informatics.immregistries.org/hub/es/topic/7).
- Engines retrieving data from other systems, interpreting medical records, or
  inferring missing information (not covered by any current topic).
- Clinician workflow, user interface, and presentation of results. This
  includes calling CDS at points in an EHR workflow, which is the role of CDS
  Hooks (see [Related work](content/00-background.md#related-work)).
- Persisting patient data in the engine between requests (not covered by any
  current topic).
- Judging whether past doses were given correctly. Dose evaluation says
  whether a dose counts toward the current recommendation; judging past
  practice would need to know which conditions applied when each dose was
  given (not covered by any current topic; see
  [WD-26](content/90-working-decisions.md#wd-26)).
- Who may send or receive this information, and how it is used, disclosed, or
  protected (not covered by any current topic).

---

# Background

## Use cases {#use-cases}

The interface serves two primary use cases.

1. **Access to CDS from any provider.** An immunization information system
   (IIS), electronic health record (EHR), pharmacy system, public health
   application, or any other health information system calls immunization CDS
   services from different vendors and organizations through one common
   integration. It can change or add engines without building a new interface.

2. **Testing and validation.** A testing platform sends published test cases
   to a CDS engine through the same interface and compares the results with the
   expected outcomes. See [Testing and validation](content/04-fhir-and-testing.md#testing).

## International by design {#international}

Early work came from the United States immunization community. Collaboration
with international participants has shown that the concepts do not depend on
any one country, schedule, or terminology system. The interface therefore
supports jurisdiction-specific policies, schedules, and coding systems without
requiring a particular forecasting method. National or system-level guides may
later constrain it, for example by requiring certain code systems or Contextual
Conditions.

## Basis and history {#basis}

This work builds on the published
[ImmDS 1.0.0 Implementation Guide](https://hl7.org/fhir/us/immds/) (STU1,
FHIR R4, US Realm). It keeps that guide's stateless request-and-response model,
built on the `$immds-forecast` operation, and extends what the request and
response can carry. It targets FHIR R6 and does not need to remain
wire-compatible with the R4 guide ([WD-9](content/90-working-decisions.md#wd-9)).

The [Scope](content/00-scope.md#scope) follows the "Latest Proposed Language" on the
HL7 Public Health Work Group's
[Immunization Decision Support](https://confluence.hl7.org/spaces/PHWG/pages/230556918/Immunization+Decision+Support)
page. HL7 Public Health, the sponsoring work group, judged that the expanded
scope fits within the existing project scope statement,
[PSS-2764](https://jira.hl7.org/browse/PSS-2764), so the PSS is not being
revised. This Topic Reference is where the scope is stated in full
([WD-8](content/90-working-decisions.md#wd-8)).

## Related work {#related-work}

| Work | Relationship |
|---|---|
| [ImmDS 1.0.0](https://hl7.org/fhir/us/immds/) | The published R4 interface this work extends. |
| [CDS Contextual Conditions, topic 7](https://informatics.immregistries.org/hub/es/topic/7) ([Topic Reference](https://immregistries.github.io/contextual-conditions/latest/)) | Defines what a Contextual Condition is, how Guidance Sources (there called Schedule Authorities) define conditions, and how condition code systems are published. This topic defines how conditions travel in the FHIR request and how support is reported; see [Contextual Conditions in the request](content/01-service-interaction.md#contextual-conditions). |
| [HL7 v2 Contextual Conditions Exchange, topic 137](https://informatics.immregistries.org/hub/es/topic/137) | The HL7 v2 representation of Contextual Conditions. |
| CDS Hooks | Calls decision support at points in an EHR workflow and turns results into clinician-facing cards. A CDS Hooks service can call an ImmDS + HALO engine rather than rebuild forecasting logic, and can gather patient information from other systems, which this interface leaves out. The two are complementary layers. |
| CDC Clinical Decision Support for Immunization (CDSi) and other forecasting methods | CDSi and the methods behind other national and commercial engines are complementary. This interface is a common layer through which they can be reached; it does not replace them. |
| [Vaccination CDS guide (EUVABECO)](https://build.fhir.org/ig/EUVABECO/VCDS/) | A European FHIR guide with similar functions, including a questionnaire for patient context. The two efforts should stay aligned ([OQ-18](content/90-working-decisions.md#oq-18)). |
| [SITT Forecasting and Immunization Test Suite (FITS)](https://tools.valitheus.com/fits/#/home), formerly NIST FITS | The primary target testing platform for the [testing use case](content/04-fhir-and-testing.md#testing). It moved from NIST to Prometheus Computing, LLC, and is now part of the Standards & Interoperability Testing Tools (SITT) at [Valitheus](https://valitheus.com/). See [Testing platform: SITT FITS](content/04-fhir-and-testing.md#sitt-fits). |
| Step Into CDSi | A demonstration engine and client that use the draft interface. |
| Immunization Vocabularies Collaborative (IVC) | A possible publisher of code systems, such as forecast status values and Contextual Condition code systems. |
| [ImmDS + HALO FHIR IG working draft](https://github.com/immregistries/immds-halo-fhir-ig-working-draft) | The September 2026 technical draft. It is to become a product of this Topic Reference ([WD-1](content/90-working-decisions.md#wd-1)). |

---

# Service Interaction

## The interaction at a glance

A requesting system sends one stateless request. The CDS engine evaluates it
against one Knowledge Base and returns the results. Nothing is remembered
between requests.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart TB
  R["<b>Request</b><br/><br/>Assessment date<br/>Patient: date of birth and other demographics<br/>Immunization history<br/>Contextual Conditions (optional)<br/>Requested Knowledge Base (optional)"]
  E["<b>CDS engine</b><br/><br/>Applies one Knowledge Base"]
  O["<b>Response</b><br/><br/>Dose evaluations<br/>Recommendations<br/>Knowledge Base used<br/>Support report: conditions used, ignored, unsupported, or invalid<br/>Additional context suggested<br/>Messages: warnings, partial results, errors"]
  R -->|"one request"| E -->|"one response"| O
```

*Figure 1. One stateless request and response, from a requesting system or testing platform. The engine sees only what the request contains.*

## Terms {#terms}

Each term is defined once here and linked from elsewhere. Terms owned by
[topic 7](https://informatics.immregistries.org/hub/es/topic/7) link to its
definitions rather than repeating them.

| ID | Term | Working definition |
|---|---|---|
| T-1 | **Requesting system** | The system that assembles the patient information and asks for evaluations and recommendations: an IIS, EHR, pharmacy system, public health application, CDS Hooks service, or testing platform. |
| T-2 | **CDS engine** | The service that evaluates the request against a Knowledge Base and returns evaluations and recommendations. Also called a forecaster. It is identified separately from the Knowledge Base and the Guidance Source. See [Engine identity](content/02-knowledge-bases-and-capabilities.md#engine-identity). |
| T-3 | **Testing platform** | A requesting system that sends test cases and compares the engine's results with expected outcomes. |
| T-4 | **Assessment date** | The date for which the evaluation and forecast are calculated. It is normally today, and may be another date for testing or review. Contextual Conditions are asserted as applying on this date. |
| T-5 | **Immunization history** | The vaccination events supplied in the request, as recorded. |
| T-6 | **Evaluated history** | The immunization history after the engine has judged each dose against the guidance, expressed as dose evaluations. |
| T-7 | **Dose evaluation** | The engine's judgment of one supplied dose for one target disease: for example valid, not valid, or valid but not counted toward the series, with a reason. |
| T-8 | **Recommendation** | The engine's patient-specific forecast for one target disease, or for one vaccine where a specific vaccine is recommended: status, reason, dates, and related details. |
| T-9 | **Target disease** | The disease a dose or recommendation protects against. It is the organizing key of a recommendation, replacing the undefined idea of a "vaccine group" ([WD-13](content/90-working-decisions.md#wd-13)). |
| T-10 | **Forecast status** | Where the patient stands for a target disease, such as due, overdue, complete, or not recommended. Proposed as a standardized code set ([WD-14](content/90-working-decisions.md#wd-14)). |
| T-11 | **Forecast reason** | Why that status applies to this patient, such as a contraindication or a risk condition. More open than status, and may carry several codes. |
| T-12 | **Recommendation category** | How the Guidance Source classifies the recommendation, such as routine, risk-based, shared clinical decision-making, or mandatory. It is not patient-specific. See [Recommendation category](content/03-evaluations-and-recommendations.md#recommendation-category). |
| T-13 | **Contextual Condition** | A coded, neutral fact about the patient's circumstances that may affect a recommendation. Defined by [topic 7](https://immregistries.github.io/contextual-conditions/latest/). HALO factors are Contextual Conditions. |
| T-14 | **Guidance Source** | The organization or recommending body whose clinical guidance informs the CDS evaluation or recommendation, such as a national advisory committee or a health department's own policy. It decides which factors affect its guidance and defines the Contextual Conditions its guidance needs, as described by [topic 7](https://immregistries.github.io/contextual-conditions/latest/#authorities), which still calls it a Schedule Authority. Formerly called Schedule Authority here ([WD-20](content/90-working-decisions.md#wd-20)). Codes that identify Guidance Sources are proposed by [CDS Schedule Source](https://immregistries.github.io/cds-schedule-source/latest/). See [Knowledge Bases](content/02-knowledge-bases-and-capabilities.md#knowledge-bases). |
| T-15 | **Knowledge Base** | A named, versioned, complete rule set that a requesting system can select, as it actually sits in the engine. It puts into operation guidance from one or more Guidance Sources, together with any jurisdictional or local configuration. It understands particular code systems for vaccines and Contextual Conditions ([WD-24](content/90-working-decisions.md#wd-24)). This interface does not define its contents. A CDS engine applies one Knowledge Base per request. See [Knowledge Bases](content/02-knowledge-bases-and-capabilities.md#knowledge-bases). |
| T-16 | **Support report** | The part of a response that says which submitted conditions and vaccine codes the engine used, ignored, did not support, or found invalid. |
| T-17 | **Capability discovery** | Asking an engine what it supports, such as its Knowledge Bases, code sets, and versions, before sending patient data. See [Capability discovery](content/02-knowledge-bases-and-capabilities.md#capability-discovery). |
| T-18 | **Clinical determination** | Proposed: what a Contextual Condition led to in a result, such as immunity, an antigen or vaccine product contraindication, a non-indication, or a risk-based indication. The engine reaches it by applying the Knowledge Base; the requesting system asserts only the condition. See [How Contextual Conditions affect a result](content/03-evaluations-and-recommendations.md#condition-effects) ([OQ-27](content/90-working-decisions.md#oq-27)). |

<!-- CONFIRM: These definitions are first drafts for the 12 November 2026 discussion. Expect them to change. -->

## Responsibilities {#responsibilities}

**The requesting system** supplies the best patient information it has:
demographics, immunization history, and any known Contextual Conditions. It
sends them in the codes the selected Knowledge Base understands, such as CVX
for vaccines where the Knowledge Base uses CVX
([WD-24](content/90-working-decisions.md#wd-24)). It decides how that information is
gathered. It is responsible for reading the
support report and accounting for anything the engine did not consider.

**The CDS engine** must be able to run the Knowledge Base it applies, and
produces results only from the request. It does not
retrieve data from other systems, interpret medical records, infer missing
information, or keep patient data between requests. It reports what it did
and did not consider, because safety comes from making limits visible, not
from assuming the engine handles everything.

**Clinicians and programs** remain responsible for decisions. Most of a
response is structured data for downstream systems, not something to show a
clinician as it is. Some parts, such as a recommendation's narrative
description, are written to be shown to clinicians.

## Request {#request}

| ID | Input | Purpose | Status |
|---|---|---|---|
| REQ-1 | Assessment date | The date the forecast is calculated for | Required |
| REQ-2 | Patient | Date of birth is the minimum; other demographics are optional | Required |
| REQ-3 | Immunizations | The immunization history | Zero or more |
| REQ-4 | Contextual Conditions | Asserted facts beyond demographics and history | Zero or more |
| REQ-5 | Knowledge Base and version | Selects one Knowledge Base the engine offers, and optionally its version | Optional. Without it, the engine's default Knowledge Base; without a version, that Knowledge Base's default version, usually the latest ([WD-22](content/90-working-decisions.md#wd-22)) |

## Response {#response}

| ID | Output | Purpose |
|---|---|---|
| RES-1 | Dose evaluations | One per supplied dose and target disease |
| RES-2 | Recommendations | The patient-specific forecast |
| RES-3 | Knowledge Base used | The rule set and version actually applied |
| RES-4 | Engine identity | Proposed: the engine, version, and release that produced the result ([OQ-23](content/90-working-decisions.md#oq-23)) |
| RES-5 | Support report | Submitted conditions and vaccine codes used, ignored, unsupported, or invalid |
| RES-6 | Additional context suggested | Conditions the engine could use if they were supplied |
| RES-7 | Messages | Informational notes, warnings, partial results, and blocking errors |
| RES-8 | Condition effects | Proposed: for each recommendation, the Contextual Conditions that affected it and the clinical determination they led to. See [How Contextual Conditions affect a result](content/03-evaluations-and-recommendations.md#condition-effects) ([OQ-24](content/90-working-decisions.md#oq-24), [OQ-27](content/90-working-decisions.md#oq-27)) |

Results are temporary. They apply to the request that produced them and are
replaced by the next evaluation, not updated in place. A requesting system may
keep them for its own audit or legal reasons, which is outside this interface.

## Contextual Conditions in the request {#contextual-conditions}

What a Contextual Condition is, including datatypes, the meaning of absence,
evaluation dates, and who defines conditions, belongs to
[topic 7](https://immregistries.github.io/contextual-conditions/latest/).
That topic leaves three things to this interface. This section covers them.

```mermaid
flowchart TB
  subgraph T7["Topic 7: CDS Contextual Conditions"]
    direction TB
    A["What a condition means,<br/>its datatype, and who defines it"]
    B["Absence is unknown, never No"]
    C["A meaningful date is<br/>its own condition"]
  end
  subgraph T1["Topic 1: this interface"]
    direction TB
    D["How conditions travel<br/>in the FHIR request"]
    E["How an engine declares<br/>which conditions it supports"]
    F["How a response reports used,<br/>ignored, unsupported,<br/>and invalid conditions"]
  end
  T7 -->|"concept used by"| T1
```

*Figure 2. Topic 7 owns the concept. This topic owns how it is exchanged and how support is reported.*

> **Changed in v0.6.0, feedback wanted:** Added that support for a condition can be partial, by target disease or by use. From comments on Contextual Conditions.

1. **How conditions travel.** Each asserted condition is sent as a coded fact
   with a value. The condition is identified by its Guidance Source's code
   system. Only asserted conditions are sent. The FHIR representation is in
   [FHIR model](content/04-fhir-and-testing.md#fhir-model).
2. **How support is declared.** See
   [Capability discovery](content/02-knowledge-bases-and-capabilities.md#capability-discovery).
3. **How support is reported.** Each response says, for every submitted
   condition, whether the selected Knowledge Base used it, ignored it, does not
   support it, or found it invalid. "Unsupported" does not mean wrong. It means
   the engine could not act on it and the requesting system must consider it
   another way. These states are defined in topic 7's
   [distinct input states](https://immregistries.github.io/contextual-conditions/latest/#distinct-input-states).
   Support can also be partial. A Knowledge Base may use a condition for
   some target diseases but not others, for example hepatitis B but not
   varicella, or for some uses but not others, for example as a
   contraindication but not as an indication for risk-based vaccination. How
   partial support is declared and reported is open
   ([OQ-31](content/90-working-decisions.md#oq-31)).

An engine may also return **additional context suggested**: conditions it
could use if they were supplied. A broad condition such as "planning
international travel" may lead an engine to suggest more specific ones, such
as destination or departure date. The requesting system chooses whether to
gather them and resubmit. The engine does not know or care which pattern the
caller follows; each request stands alone.

**Questionnaires are optional extras.** An engine may publish a FHIR
`Questionnaire` whose answers map directly to the Contextual Conditions it
supports, so that requesting systems can reuse the questions to collect
information from patients or clinicians. The forecast request itself carries
conditions, not questionnaire responses.

---

# Knowledge Bases, Engines, and Capabilities

## Knowledge Bases {#knowledge-bases}

Guidance Sources publish guidance. CDS engines run Knowledge Bases that put
that guidance into operation. Both are defined in
[Terms](content/01-service-interaction.md#terms). This section covers how they appear in
the interface.

```mermaid
flowchart LR
  SA1["Guidance Source A<br/>e.g., a national advisory committee"]
  SA2["Guidance Source B<br/>e.g., a travel medicine body"]
  SA3["Local or jurisdictional adaptation"]
  subgraph ENG["CDS engine"]
    direction TB
    KB1["Knowledge Base 1<br/>guidance from A"]
    KB2["Knowledge Base 2<br/>guidance from A and B, plus local adaptation"]
  end
  SA1 -->|"published guidance"| KB1
  SA1 --> KB2
  SA2 --> KB2
  SA3 --> KB2
  REQ["Request<br/>selects Knowledge Base 2"] --> KB2
  KB2 --> RES["Response<br/>Knowledge Base used: 2<br/>each recommendation names<br/>the Guidance Source behind it"]
```

*Figure 3. A Knowledge Base may combine guidance from several Guidance Sources. A request selects one whole Knowledge Base; it never mixes Guidance Sources itself.*

<!-- CONFIRM: Figure 3 is the first version of the Knowledge Base graphic requested at the 29 October 2026 meeting. It needs review. -->

- **One Knowledge Base per request.** The engine applies one Knowledge Base
  and one version, and says which it used. See
  [Selecting a Knowledge Base](#knowledge-base-selection).
- **No mixing at request time.** If guidance from several Guidance Sources
  must be combined, the engine publishes that combination as its own
  Knowledge Base. The requesting system cannot assemble Guidance Sources in a
  request.
- **Guidance Source behind each result.** Within one Knowledge Base, different
  recommendations may come from different Guidance Sources. For example,
  influenza guidance from one and tuberculosis guidance from another, for the
  same patient. A result can name the Guidance Source that applies to it.

**Roles.** This interface uses two roles, the Guidance Source and the
Knowledge Base ([WD-20](content/90-working-decisions.md#wd-20)). The Guidance Source
is where recommendations come from: the organization or recommending body
whose clinical guidance informs the evaluation or recommendation. It may be a
national advisory committee or public health agency, or a state or local
health department's own policy. The Knowledge Base is what the engine actually
applies, built from one or more Guidance Sources. The interface gives a way to
say which Guidance Source is behind a result. Whether a source is
authoritative, or a good source, is outside this interface. Earlier versions
called the Guidance Source a "Schedule Authority"; "authority" suggested legal
or enforcement power that many sources do not have.

Publishing Contextual Condition code systems adds a third role, the
terminology steward, defined by
[topic 7](https://immregistries.github.io/contextual-conditions/latest/#authorities)
together with how these three replace the four roles of earlier sources
([WD-11](content/90-working-decisions.md#wd-11)).

Where the Guidance Source is recorded is under discussion
([OQ-6](content/90-working-decisions.md#oq-6)). If it is recorded as a code, the
codes would come from
[CDS Schedule Source](https://immregistries.github.io/cds-schedule-source/latest/),
the topic that proposes how Guidance Sources are identified and tracked. FHIR currently records it in the
`authority` element, and allows at most one on `ImmunizationEvaluation` and on
`ImmunizationRecommendation`, at the resource level, as a reference to an
organization. Change requests propose allowing several, moving the
recommendation's `authority` down to each recommendation, and possibly
allowing a code rather than an organization reference (see
[FHIR change requests](content/04-fhir-and-testing.md#change-requests)). Nothing in
this interface is fixed at the technical level yet, so the element's name
could also change to match. Discussion so far has raised two concerns: whether
the Guidance Source is an attribute of the Knowledge Base, of each
recommendation, or both, and whether recording it in several places will
confuse readers.

### What a Knowledge Base is {#knowledge-base-concept}

A Knowledge Base is a named, complete body of rules that a requesting system
can select. It is the rule set as it actually sits in the engine: the
guidance it puts into operation, together with any configuration, local
policy, and adjustments made where it runs. Some projects, such as CDSi,
publish artifacts an engine may start from. A Knowledge Base is not that
starting point. It is the final state in the engine.

This interface does not define what a Knowledge Base contains, how it is
structured, or how an engine turns a Guidance Source's guidance into results
([WD-21](content/90-working-decisions.md#wd-21)). It says only that Knowledge Bases
exist, that each is named and versioned, and that a request can select one.

- **Its own codes.** A Knowledge Base understands vaccines and Contextual
  Conditions through particular code systems, such as CVX for vaccines and a
  Guidance Source's code system for conditions, and uses particular
  conditions. Selecting a Knowledge Base therefore also selects how the
  request must express vaccines and conditions, and which conditions can
  affect the result ([WD-24](content/90-working-decisions.md#wd-24)).
- **Named by each engine.** Each engine names its own Knowledge Bases. No
  national or international registry is required, though nothing here
  prevents one.
- **No base-versus-local comparison.** The interface does not describe how a
  Knowledge Base differs from published guidance or from any starting point.
  Systems put guidance into operation in very different ways, and this
  interface does not try to define them.
- **Documentation by other means.** An engine still needs to document for its
  users how its Knowledge Bases work. That is done outside this interface,
  for example in system documentation. An engine may also publish more
  detailed information about its Knowledge Bases, including through this
  interface; nothing here prevents it.

> **Changed in v0.6.0, feedback wanted:** New section explaining how OQ-22 was resolved: a Knowledge Base is the final configured version, and intermediate stages are not represented. From comments on OQ-22.

### Guidance and its implementation are not traced {#knowledge-base-not-traced}

A Knowledge Base is the final version that runs in the engine, with any
local configuration already included. The interface does not represent the
stages it passed through, such as a published starting point and the local
changes made to it. A response therefore cannot say that a Knowledge Base was
modified locally: there is no intermediate version to compare it with
([OQ-22](content/90-working-decisions.md#oq-22), resolved by
[WD-21](content/90-working-decisions.md#wd-21)).

Tracing how a Guidance Source's recommendations become the rules an engine
actually runs is important, but this interface does not standardize it. It
depends on how guidance is published and how Knowledge Bases are put
together, and this interface standardizes neither. An engine documents its
Knowledge Bases by other means, and may publish more.

### Selecting a Knowledge Base {#knowledge-base-selection}

Many engines today offer one Knowledge Base in production and give no choice.
This interface lets an engine offer more than one Knowledge Base, and more
than one version of each, without requiring either
([WD-22](content/90-working-decisions.md#wd-22)).

- **Optional in the request.** A request may name a Knowledge Base and a
  version. If it names no Knowledge Base, the engine applies its default. If
  it names a Knowledge Base but no version, the engine applies that Knowledge
  Base's default version, usually the latest.
- **For choosing an alternative.** Naming a Knowledge Base is how a requesting
  system chooses one other than the default, such as an earlier version or a
  different jurisdiction's rules.
- **No obligation on either side.** A requesting system does not need to know
  every Knowledge Base an engine offers. An engine does not need to support
  every Knowledge Base, or every past version of one.
- **Named in the response.** The engine says which Knowledge Base and version
  it applied.

How Knowledge Bases and versions are identified, what status each version
carries, how provenance is recorded, and whether a response warns when the
version used is not the latest, are open
([OQ-5](content/90-working-decisions.md#oq-5)). Whether Knowledge Bases should be
signed or attested is also open
([OQ-26](content/90-working-decisions.md#oq-26)).

### Knowledge Base requirements {#knowledge-base-requirements}

Community comments proposed that a Knowledge Base declare named requirements
an engine must meet to run it, for example `AGE_BASED_1_0_0`,
`RISK_BASED_1_0_0`, or `INTERNATIONAL_CODES_1_0_1`. An engine checks them to
decide whether it can support that Knowledge Base.

> **Changed in v0.6.0, feedback wanted:** Reworded to explain the mechanism: discovery lists Knowledge Bases and lets a system retrieve details about each, some standardized and some specific to the engine. From comments on Knowledge Base requirements.

This interface would provide the mechanism, not the requirements. Through
[capability discovery](#capability-discovery), a requesting system could
list the Knowledge Bases an engine offers and then retrieve details about
each one, including the requirements it states and which of them the engine
meets ([WD-23](content/90-working-decisions.md#wd-23)). The requirements themselves
would be defined and published separately, for example by a Guidance Source
or a national effort.

Some of those details would be standardized, such as how Knowledge Bases are
listed and identified. Others would depend on the engine and on what its
authors choose to expose. For example, an engine whose Knowledge Base is
built from CDSi could offer the CDSi XML files it runs on. The mechanism has
not been designed yet ([OQ-8](content/90-working-decisions.md#oq-8),
[OQ-30](content/90-working-decisions.md#oq-30)).

Requirements are closely tied to declaring support for specific Contextual
Conditions and vaccine codes ([OQ-19](content/90-working-decisions.md#oq-19)). The
working position is that an engine can report and describe each Knowledge
Base it offers and what that Knowledge Base supports, and that this
description places responsibilities on both sides
([WD-24](content/90-working-decisions.md#wd-24)):

- **The engine** must meet the Knowledge Base's requirements to run it.
- **The requesting system** must be able to send what the Knowledge Base
  understands. If a Knowledge Base uses CVX codes for vaccines, the
  requesting system must send CVX codes. If it uses certain Contextual
  Conditions, its results can take them into account only if the requesting
  system supplies them.

What the description looks like, and how a requesting system checks it before
sending a request, is open ([OQ-30](content/90-working-decisions.md#oq-30)).

## Documentation of the rule behind a result {#rule-documentation}

Implementers asked for a way to point from a recommendation to the rule that
produced it: the specific decision support logic for that target disease. At
least one engine already returns a URL for this. Useful content could include
a link, a version, and a date. It complements, but differs from:

- the recommendation's description, which carries clinical information for the
  user; and
- the Knowledge Base used, which identifies the rule set as a whole.

Candidate FHIR approaches include an element or extension on the
recommendation that references a `PlanDefinition`, `Library`, or
`DeviceDefinition`, or simply carries a URL. Whether to expose rule URLs is
each engine's choice; the interface only needs a place to put them
([OQ-13](content/90-working-decisions.md#oq-13)).

## Engine identity {#engine-identity}

<!-- CONFIRM: Engine identity has been discussed by the group but not agreed. This section is a placeholder for discussion (OQ-23). -->

The CDS engine is the software that runs a Knowledge Base. It is distinct from
the Knowledge Base it applies and from the Guidance Sources whose guidance
that Knowledge Base puts into operation. One engine may offer several
Knowledge Bases, and one Knowledge Base may run on more than one release of an
engine.

Identifying the engine itself, such as its product name, version, and release,
has been discussed as useful alongside the Knowledge Base used. For example, it
could show whether a change in results came from new software or from changed
rules. Whether a response must identify the engine, and how, is open
([OQ-23](content/90-working-decisions.md#oq-23)).

## Capability discovery {#capability-discovery}

A response's support report says what happened in one request. Capability
discovery lets a requesting system ask an engine what it supports in general,
before any patient data is sent. Keeping them apart stops the forecast response
from becoming overloaded
([WD-6](content/90-working-decisions.md#wd-6)).

> **Changed in v0.6.0, feedback wanted:** Historical vaccine codes are no longer called "not a valid vaccine"; Contextual Conditions can be described as supported for some target diseases or uses. From comments on capability discovery.

Discovery may describe:

- the engine itself: product, version, and release (see
  [Engine identity](#engine-identity));
- the Knowledge Bases offered, with versions, the Guidance Sources they draw
  on, effective dates, and documentation;
- the [Knowledge Base requirements](#knowledge-base-requirements) the engine
  meets;
- for each Knowledge Base, the code sets it uses, such as vaccine and
  Contextual Condition code systems, with their versions, so a requesting
  system knows what it must send
  ([WD-24](content/90-working-decisions.md#wd-24));
- the target diseases each Knowledge Base forecasts, and the vaccines that
  count toward each;
- vaccine codes recognized, with a status for each: recognized as a
  historical code, recognized but not evaluated, or evaluated and used in
  recommendations;
- concepts the engine does not handle at all, such as an engine that does not
  forecast rabies vaccine;
- Contextual Conditions recognized, with a status for each: ignored, used only
  to suggest missing context, or affecting results, and for a condition that
  affects results, which target diseases and uses (such as contraindication
  or indication) it affects ([OQ-31](content/90-working-decisions.md#oq-31)); and
- any `Questionnaire` resources the engine publishes for collecting
  conditions.

Two delivery patterns have been discussed: a dedicated operation that returns
everything in one bundle, and artifacts published at stable addresses
(`CapabilityStatement`, `ValueSet`, `ConceptMap`, `ObservationDefinition`) with
a light index. The September FHIR draft has only a basic `CapabilityStatement`
and one `ObservationDefinition` example. No design has been chosen
([OQ-8](content/90-working-decisions.md#oq-8)).

---

# Evaluations and Recommendations

This chapter covers what the results say. The terms are defined in
[Terms](content/01-service-interaction.md#terms); the FHIR elements that carry them
are in [FHIR model](content/04-fhir-and-testing.md#fhir-model).

## Tiers of standardization {#tiers}

Not every element needs the same level of agreement. Discussion so far
suggests two tiers:

| Tier | Elements | Approach |
|---|---|---|
| Standardized | Target disease, forecast status, dose validity | A shared code set, ideally published at hl7.org, so any requesting system can act on the value without knowing the engine |
| Published by the Guidance Source or engine | Forecast reason, series, season, recommendation category, dose number | Codes defined by the Guidance Source or engine and published so they can be looked up. FHIR allows a standard code and a local code side by side in one element |

<!-- CONFIRM: The tier assignment of each element is a working proposal from the 17 September 2026 meeting. -->

> **Changed in v0.6.0, feedback wanted:** New paragraph: the interface defines how elements are sent; which ones to implement is the implementer's decision. From comments on OQ-29.

Much of what this chapter describes is optional or recommended rather than
required. The interface defines how an element is represented if it is
sent; which elements to implement is each implementer's decision.

## Organized by target disease {#target-disease}

Recommendations and evaluations are organized by **target disease**.
Discussion on 17 September 2026 concluded:

- Target disease is always given on a recommendation, and there may be more
  than one. A measles, mumps, and rubella recommendation lists three target
  diseases, as three separate repeats, not three codes inside one concept.
- "Vaccine group" is not a defined concept and should not be used. Not
  otherwise specified (NOS) vaccine codes, such as the CVX "unspecified
  formulation" codes, should not stand in for a disease.
- The vaccine code is given only when a specific vaccine is recommended. The
  current FHIR definition of `ImmunizationRecommendation.recommendation.vaccineCode`
  mixes these ideas and needs correcting.
- The evaluation side needs the same structure: an evaluation may count toward
  more than one target disease.

At least one engine is changing its target disease output to a list in its
next release.

## Forecast status and reason {#status-and-reason}

**Forecast status** says where the patient stands. **Forecast reason** says
why. Keeping them apart lets status be standardized while reasons stay open.

Points from discussion so far:

- Today's status values are a temporary code set. A standard set is needed,
  with an example binding in the guide.
- Engines differ. One engine uses **Conditional** to tell the user to consider
  the patient's circumstances; that value is not in the current LOINC list.
  CDSi has no "conditional": it uses *complete* (no dates), *not recommended*
  (for example, between seasons), and *not complete* for everything with a
  date, with a risk-based recommendation category where relevant.
- **Not available** has been used to mean the engine does not forecast this
  target disease at all. That is arguably a capability, not a patient status
  ([OQ-32](content/90-working-decisions.md#oq-32)).
- A contraindication should be traceable to its reason, for example
  "contraindicated", with the reason "allergy to neomycin".
- Long-standing reason code sets exist. Mapping them is a wider conversation.
  FHIR's ability to send several codes lets an engine send a standard code with
  its legacy one.
- There is concern about mixing the strength of a recommendation with what is
  recommended.

> **Changed in v0.6.0, feedback wanted:** Added that Conditional remains relevant when no patient-specific conditions are reported. From comments on forecast status.

A working model from the team behind the ICE engine (see
[How Contextual Conditions affect a result](#condition-effects)) proposes
reasons such as *contraindicated antigen*, *contraindicated vaccine*, *not
indicated*, and *risk indication*, with the contraindicated antigens or
vaccine products listed in their own elements. That would make a
contraindication traceable to what it applies to. For a risk-based
indication, the model replaces today's **Conditional** status with a separate
recommendation in the risk-based category. When conditions are reported,
an engine can return such more precise recommendations. When no
patient-specific conditions are reported, Conditional remains relevant: it
tells the user that the patient's circumstances may change the
recommendation ([OQ-14](content/90-working-decisions.md#oq-14)).

## Recommendation category {#recommendation-category}

Guidance Sources increasingly classify recommendations: routine,
risk-based, shared clinical decision-making, catch-up, mandatory by law, or
recommended but not mandatory. Without a way to send this classification,
systems may drop or downgrade recommendations that are valid but look
"optional".

> **Changed in v0.6.0, feedback wanted:** The category now reflects the Guidance Source's intent rather than being passed on unchanged, since turning guidance into rules can need interpretation. From comments on recommendation category.

- The category reflects the Guidance Source's intent, as its experts define
  it; it is not a determination made by the engine. Turning guidance into
  rules may need some interpretation, so the category cannot always be passed
  on exactly as published. The interface does not interpret it or attach
  workflow to it.
- It is optional. Without it, the timing, validity, and status of a
  recommendation mean the same.
- It is distinct from forecast status (when), forecast reason (why for this
  patient), and the Guidance Source (who).
- Each Guidance Source defines its own categories. There is no international
  value set, and categories may not map across Guidance Sources.

A LOINC observation for *Immunization Recommendation Category* has been
proposed for HL7 v2 messaging. How to represent it in FHIR is open
([OQ-9](content/90-working-decisions.md#oq-9)).

## More than one recommendation for a target disease {#multiple-recommendations}

The discussion so far assumes one recommendation per target disease. An
engine may return more than one, and each case raises its own design
questions.

**Different dates by vaccine product or series pathway.** The next dose may be
due on different dates depending on the product used or the series pathway
followed. For example, a patient may be recommended for COVID-19 vaccination
with the next dose in 4 weeks if one product is used and in 8 weeks if another
is used. This applies to COVID-19 and meningococcal B (MenB) vaccines, and
possibly others. The requesting system needs to know which dates go with which
product or pathway. These could be separate recommendations, each with a
vaccine code or series, or one recommendation with several date sets
([OQ-20](content/90-working-decisions.md#oq-20)).

**Different recommendation categories.** An engine may return several
recommendations for one target disease, each with a different recommendation
category and possibly different dates. For a 6-month-old, an engine such as
ICE could return two MMR recommendations: a risk-based one that applies now if
certain risk factors are present, and a routine one due at 12 months. Both can
be useful together. Here the recommendation category is what tells the two
apart, which strains the point above that category is optional
([OQ-21](content/90-working-decisions.md#oq-21)).

The ICE working model gives a second example. For an unvaccinated patient
aged 50 to 74 with chronic heart disease, the engine would return two RSV
recommendations: a risk-based one, recommended now, naming the condition that
led to it; and a routine one, recommended in the future at age 75. Today the
same engine returns a single recommendation with the status Conditional and a
high-risk reason. The model lists support for several recommendations for
one target disease, each with its own category or immunization pathway, as
an output need.

> **Changed in v0.6.0, feedback wanted:** Added the two ways several recommendations can relate: both apply, or alternative pathways. From comments on this section.

In both cases, a requesting system that expects one recommendation per target
disease may show only one, or treat them as conflicting. The response needs to
make clear how the recommendations relate to each other. They can relate in
two ways. Both may apply, as with the early and routine MMR recommendations
for an infant at risk. Or they may be alternative pathways, of which the
patient follows one, as with the risk-based and routine RSV recommendations
for an adult.

<!-- CONFIRM: Raised in community comments, November 2026; not yet discussed by the group. Confirm that MenB and COVID-19 are the right examples to name. -->

## How Contextual Conditions affect a result {#condition-effects}

<!-- CONFIRM: This section reports a working model shared by HLN Consulting, the team behind the ICE engine, in December 2026. The group has not yet discussed it. The determination names, definitions, examples, and output fields are the model's, not agreed positions. -->

When a Contextual Condition changes a result, the requesting system and the
clinician need to know what changed and why. A working model from HLN
Consulting, the team behind the ICE engine, sorts what a condition can lead
to into five **clinical determinations**, with three kinds of outcome.

| Clinical determination | What it establishes | Outcome |
|---|---|---|
| Immunity | The patient has acceptable evidence of immunity to a target disease, so vaccination that would otherwise apply is not indicated | Do not vaccinate for the target disease |
| Antigen contraindication | No vaccine containing a given antigen should be given, because of an increased risk of serious harm or, in limited cases, concern about effectiveness | Do not vaccinate for the target disease |
| Non-indication | Vaccination that would otherwise apply is not indicated, for another reason | Do not vaccinate for the target disease |
| Vaccine product contraindication | One or more specific vaccine products should not be given, but vaccination against the target disease is not ruled out | Avoid specific products |
| Risk-based indication | The patient's circumstances call for vaccination, or change a schedule that would otherwise apply | Vaccinate, or change the schedule |

The requesting system asserts the condition
([WD-4](content/90-working-decisions.md#wd-4)); the determination is what the engine
concludes from it by applying the Knowledge Base. Whether a response should
carry the determination, and from what code set, is open
([OQ-27](content/90-working-decisions.md#oq-27)).

> **Changed in v0.6.0, feedback wanted:** New paragraph: most often a submitted condition has no effect on a given target disease. From comments on this section.

Often a submitted condition has no effect on a given target disease. This is
probably the most common case: a condition that matters for one target
disease is irrelevant to most others. The recommendation for that target
disease is then the same as it would be without the condition, and carries
no determination. A condition can therefore change the result for one target
disease and have no effect on another, which a support report for the whole
response does not show ([OQ-24](content/90-working-decisions.md#oq-24)).

**Output the model proposes.** Beyond status and reason, a recommendation
would carry:

- its [recommendation category](#recommendation-category), such as routine,
  shared clinical decision-making, risk-based, or if protection is desired;
- the Contextual Conditions that contributed to it, in the codes of the
  Knowledge Base applied ([OQ-24](content/90-working-decisions.md#oq-24));
- the clinical determination they led to;
- the contraindicated antigens or vaccine products, where there are any
  ([OQ-28](content/90-working-decisions.md#oq-28));
- supplemental guidance: narrative text to help interpret the result and
  support clinical decisions ([OQ-29](content/90-working-decisions.md#oq-29)); and
- where needed, more than one recommendation for a target disease (see
  [More than one recommendation](#multiple-recommendations)).

**Examples.** The model gives one example of each determination, comparing
the engine's output today with the proposed output. Conditions are
identified by CDSi codes. These examples illustrate the model; they are not
clinical guidance.

| Determination | Condition and target | Output today | Proposed output |
|---|---|---|---|
| Immunity | History of varicella disease; varicella | Not recommended; reason proof of immunity or disease documented | The same, plus category routine and the contributing condition |
| Antigen contraindication | Severe allergic reaction to a previous vaccination; the antigen involved | No sign of the contraindication | Not recommended; reason contraindicated antigen; the contraindicated antigen as a target disease code; the contributing condition; supplemental text |
| Non-indication | Maternal RSV vaccination; infant RSV monoclonal antibody | Forecast without considering the condition | Not recommended; reason not indicated; the contributing condition; supplemental text |
| Vaccine product contraindication | Pregnancy; influenza | No sign of the product contraindication | Recommended, with dates; reasons due now and contraindicated vaccine; the contraindicated products as CVX codes; the contributing condition; supplemental text |
| Risk-based indication | Chronic heart disease; RSV, unvaccinated, aged 50 to 74 | Conditional with a high-risk reason, or not recommended with the reason high-risk series complete, depending on the case | Two recommendations: risk-based, recommended now, with the contributing condition and supplemental text; and routine, recommended in the future at age 75 |

How this output can be represented in FHIR is in
[Representing condition effects](content/04-fhir-and-testing.md#condition-effects-fhir).

> **Changed in v0.6.0, feedback wanted:** New paragraph and WD-25: either the earliest date the Knowledge Base allows or the assessment date is acceptable, and a past date should not be over-interpreted. From comments on forecast dates.

**Forecast dates.** A condition is asserted as applying when the request is
made; the request does not say when it began
([WD-2](content/90-working-decisions.md#wd-2)). For a recommendation, including one
a condition leads to, the earliest and recommended dates may be the first
dates the Knowledge Base allows, which can be in the past, or the assessment
date. For a 70-year-old with an indication for risk-based RSV vaccination,
that is either the patient's 50th birthday or the assessment date. Either
way, the patient is due now. The working position is that both are
acceptable, and that a requesting system should not read a past date as
evidence that the patient could or should have been vaccinated then
([WD-25](content/90-working-decisions.md#wd-25)). A comment suggested always using
the assessment date for a risk-based recommendation, so that a response does
not imply the condition applied in the past.

> **Changed in v0.6.0, feedback wanted:** New paragraph and WD-26: dose evaluation says whether a dose counts toward the current recommendation, not whether it was given correctly. From comments on dose evaluation.

**Dose evaluation.** Conditions can also affect whether a past dose counts.
Evaluation in this interface says whether a dose counts toward the current
recommendation, given what the request contains. It does not judge whether
the dose was given correctly at the time
([WD-26](content/90-working-decisions.md#wd-26)). That would need to know which
conditions applied when each dose was given, and a request says only which
apply now. For example, an MMR dose given ten days before the first birthday
during a measles outbreak is evaluated against the conditions sent with the
request. If the outbreak condition no longer applies, the dose may not count
toward the routine series. Sending conditions that applied in the past would
solve this, but is too complex a requirement for this interface.

## Series, season, and doses remaining {#series-and-season}

**Series.** Knowing which series an engine selected helps trace both
evaluations and recommendations. FHIR carries series as a string; change
requests propose a coded concept.

**Season.** For seasonal vaccines, a requesting system may want to know which
season a dose was evaluated in and which season a recommendation is for. This
is supporting context that helps clinicians and patients understand a
recommendation, not something a decision depends on. At
least one engine sends this in extensions today. Change requests propose adding
season to both resources. How seasons are named is open
([OQ-15](content/90-working-decisions.md#oq-15)).

**Doses remaining.** Users asked for the number of doses left in the series. A
new element has been proposed.

## Support report and messages {#support-report}

Each response says what the engine did and did not consider:

- Contextual Conditions used, ignored, unsupported, or invalid (see
  [Contextual Conditions in the request](content/01-service-interaction.md#contextual-conditions));
- vaccine codes not recognized, or recognized but not evaluated;
- additional context suggested;
- the Knowledge Base used; and
- informational notes, warnings, partial results, or errors that blocked the
  forecast.

The September FHIR draft returns these as separate output parameters and uses
`OperationOutcome` for messages. A draft list of message types includes:

- unknown condition code;
- unsupported condition code;
- unknown or incompatible Knowledge Base;
- unsupported version;
- conflicting conditions; and
- insufficient information.

How a requesting system can reliably tell a complete result from a partial or
blocked one is open ([OQ-7](content/90-working-decisions.md#oq-7)). So is
the expected format of the support report
([OQ-25](content/90-working-decisions.md#oq-25)). When a submitted condition
is used or influences a forecast, it might also be returned with the
recommendation for that target disease, not only in the support report
([OQ-24](content/90-working-decisions.md#oq-24)).

The ICE working model proposes exactly that: each recommendation names the
conditions that contributed to it and the clinical determination they led to
(see [How Contextual Conditions affect a result](#condition-effects)). The
support report would still cover every submitted condition, including those
that changed nothing.

---

# FHIR Model and Testing

## FHIR R6 is the target {#fhir-version}

This work proposes an R6 solution ([WD-9](content/90-working-decisions.md#wd-9)).
No R4 implementation needs backward compatibility; the only known R4 work is a
partial implementation by NIST, under the former NIST Health IT Program, that
was never fully tested. If an R4 version is
needed later, a back-port will be proposed then; the project does not expect
one to be needed. Implementers working ahead of publication are targeting R6.

## FHIR model {#fhir-model}

The interaction is a FHIR operation that takes the request as input parameters
and returns the response as output parameters. It does not change server
state.

| Concept | FHIR resource | Notes |
|---|---|---|
| Forecast interaction | `OperationDefinition` | ImmDS 1.0.0 used `$immds-forecast`; the September draft uses `$immds-halo-forecast` ([OQ-3](content/90-working-decisions.md#oq-3)) |
| Patient | `Patient` | Date of birth is the minimum |
| Immunization history | `Immunization` | |
| Contextual Condition | `Observation` | Code from the Guidance Source's code system, value in `value[x]`. A meaningful date is a separate condition, not `effective[x]` ([WD-12](content/90-working-decisions.md#wd-12)) |
| Supported or suggested condition | `ObservationDefinition` | |
| Optional question set | `Questionnaire` | Answers map directly to conditions |
| Dose evaluation | `ImmunizationEvaluation` | |
| Recommendation | `ImmunizationRecommendation` | The September draft keeps one resource with many recommendation entries, as in ImmDS 1.0.0 |
| Messages | `OperationOutcome` | |
| Service declaration | `CapabilityStatement` | See [Capability discovery](content/02-knowledge-bases-and-capabilities.md#capability-discovery) |
| Rule documentation | `PlanDefinition`, `Library`, or `DeviceDefinition` | Candidates only; see [rule documentation](content/02-knowledge-bases-and-capabilities.md#rule-documentation) |

The operation's parameters in the September draft are:

- **In:** `assessmentDate`, `patient`, `immunization`, `contextualCondition`,
  `knowledgeBase`, and `knowledgeBaseVersion`.
- **Out:** `evaluation`, `recommendation`, `operationOutcome`,
  `knowledgeBaseUsed`, `contextualConditionUsed`, `contextualConditionIgnored`,
  `contextualConditionUnsupported`, and `additionalContextSuggested`.

## Changing the resources rather than extending them {#change-requests}

Several needs are met today with extensions. The working direction is to move
them into the base resources through FHIR change requests, rather than keep
permanent extensions ([WD-15](content/90-working-decisions.md#wd-15)).
`ImmunizationEvaluation` and `ImmunizationRecommendation` are not normative, so
they can still change.

| Change request | Summary | Status (10 Nov 2026) |
|---|---|---|
| [FHIR-56989](https://jira.hl7.org/browse/FHIR-56989) | `ImmunizationEvaluation.authority`: allow more than one | Submitted |
| [FHIR-56990](https://jira.hl7.org/browse/FHIR-56990) | `ImmunizationRecommendation.authority`: allow more than one | Submitted |
| [FHIR-57247](https://jira.hl7.org/browse/FHIR-57247) | Move `ImmunizationRecommendation.authority` under the recommendation element | Submitted |
| [FHIR-58655](https://jira.hl7.org/browse/FHIR-58655) | `ImmunizationRecommendation` vaccine code has a mixed definition | Submitted |
| [FHIR-58952](https://jira.hl7.org/browse/FHIR-58952) | Allow several target diseases in `ImmunizationEvaluation` | Submitted |
| [FHIR-59485](https://jira.hl7.org/browse/FHIR-59485) | `ImmunizationEvaluation.series`: string to CodeableConcept | Submitted |
| [FHIR-59486](https://jira.hl7.org/browse/FHIR-59486) | `ImmunizationRecommendation` series: string to CodeableConcept | Submitted |
| [FHIR-59487](https://jira.hl7.org/browse/FHIR-59487) | `ImmunizationEvaluation`: add season | Submitted |
| [FHIR-59488](https://jira.hl7.org/browse/FHIR-59488) | `ImmunizationRecommendation`: add season | Submitted |
| [FHIR-59489](https://jira.hl7.org/browse/FHIR-59489) | `ImmunizationRecommendation`: add doses remaining in the series | Submitted |

<!-- CONFIRM: Add any other open change requests the group is tracking, such as the rest of the seven tickets discussed on 1 October 2026, and the forecast status code set. -->

These resources are being developed in an R6 incubator. Implementers have to
decide whether to stay conformant with the current incubator or build to where
the change requests are heading. At least one implementer prefers to build as
close to the expected final form as possible, so as not to split its interface
twice ([OQ-16](content/90-working-decisions.md#oq-16)).

## Representing condition effects {#condition-effects-fhir}

The ICE working model (see
[How Contextual Conditions affect a result](content/03-evaluations-and-recommendations.md#condition-effects))
asks how its proposed output can be represented in FHIR, starting from
`ImmunizationRecommendation` as it is being developed in the R6 incubator:

- **Existing capability.** How far can existing FHIR resources, elements, and
  terminology carry the proposed output?
- **Gaps.** What information or relationships cannot be represented with
  existing standards?
- **Changes.** What additions to this guide, the underlying FHIR resources,
  or terminology are needed?

Existing elements of each recommendation that may be candidates include
`contraindicatedVaccineCode` for contraindicated products,
`supportingPatientInformation` for contributing conditions, `forecastReason`
for reasons, and `description` for supplemental text. There is no element for
a contraindicated antigen or a clinical determination, and recommendation
category is already open ([OQ-9](content/90-working-decisions.md#oq-9)). Any change
would follow the working direction of changing the resources rather than
extending them ([WD-15](content/90-working-decisions.md#wd-15)).

<!-- CONFIRM: The candidate elements are a starting point for discussion. The group has not reviewed whether they fit the proposed output, or how they appear in the current R6 incubator. -->

## Testing and validation {#testing}

Testing is the second use case in [Use cases](content/00-background.md#use-cases).
Labeling a result with its Guidance Source shows where the guidance came from, but
not whether the engine applied it correctly. Only systematic, repeated testing
shows that.

```mermaid
flowchart LR
  TC["Published test case<br/>assessment date, patient, history,<br/>Contextual Conditions, expected results"]
  TP["Testing platform"]
  ENG["CDS engine under test"]
  CMP["Compare actual with expected"]
  TC --> TP -->|"standard request"| ENG -->|"standard response"| TP --> CMP
```

*Figure 4. The same interface that serves care also lets one testing platform test any engine.*

- A common interface lets one testing platform, such as SITT FITS, test any
  conformant engine, and lets test case libraries be shared rather than
  rebuilt for each engine's interface.
- Testing can be repeated whenever schedules, codes, or engines change.
- Expected results may need to allow more than one recommendation per target
  disease (see [More than one recommendation for a target disease](content/03-evaluations-and-recommendations.md#multiple-recommendations)).
- The interface tests communication and results; it does not certify that an
  engine is clinically correct. Jurisdictions and programs decide what
  performance they require.

### Testing platform: SITT FITS {#sitt-fits}

The Forecasting and Immunization Test Suite (FITS) was built by the NIST
Health IT Program. As that program ends, its conformance and testing tools are
moving to outside organizations, mainly Prometheus Computing, LLC, so they stay
maintained and publicly available. FITS is now part of the Standards &
Interoperability Testing Tools (SITT) at [Valitheus](https://valitheus.com/),
and runs at [tools.valitheus.com/fits](https://tools.valitheus.com/fits/#/home).

- **Past work.** Earlier NIST work on FITS and the R4 ImmDS interface is
  history. It informs this work but sets no compatibility requirement
  ([WD-9](content/90-working-decisions.md#wd-9)).
- **Future work.** SITT FITS is a primary target for ImmDS + HALO support. It
  is expected to be used to test how the new CDS engines support HALO, that
  is, how they use Contextual Conditions and report the ones they do not
  support ([WD-19](content/90-working-decisions.md#wd-19)).

<!-- CONFIRM: Check how SITT FITS plans to support the R6 interface and Contextual Conditions, and its timeline, with Prometheus Computing. -->

Test cases take a lot of work to write, so a standard way to export and import
them between tools would help. Most existing test cases use relative dates,
such as "two months after birth", rather than fixed dates. FHIR resources
expect fixed dates, so a test case format may need extensions or a separate
structure ([OQ-17](content/90-working-decisions.md#oq-17)).

## Discussion examples {#examples}

These scenarios test the design. They are not clinical guidance.

| Scenario | What the response must show |
|---|---|
| Baseline: date of birth and history, no conditions | Results from the default Knowledge Base. Conditions that were not sent are unknown, not No |
| Supported condition: pregnancy asserted | The condition is reported as used. The Knowledge Base used is named |
| Unsupported condition: international travel asserted | The condition is reported as unsupported, and the effect on completeness is visible |
| Broad condition leads to suggestions | Additional context suggested, such as destination and departure date |
| Knowledge Base selected by identifier and version | The Knowledge Base actually used, or a clear error |
| Two Guidance Sources for one patient: influenza from one, tuberculosis from another | Each recommendation names its Guidance Source within one Knowledge Base |
| Combination vaccine: measles, mumps, and rubella | One recommendation with three target diseases |
| Target disease not handled, such as rabies | Reported as not handled, not as a patient status |
| Immunity: history of varicella disease | Not recommended, with the reason and the contributing condition ([OQ-24](content/90-working-decisions.md#oq-24)) |
| Antigen contraindication: severe allergic reaction to a previous vaccination | Not recommended, with the contraindicated antigen and the contributing condition ([OQ-28](content/90-working-decisions.md#oq-28)) |
| Non-indication: maternal RSV vaccination, for infant RSV monoclonal antibody | Not recommended, with the reason not indicated and the contributing condition |
| Vaccine product contraindication: pregnancy, for influenza | Recommended, with the contraindicated products |
| Risk-based indication: chronic heart disease, RSV at 50 to 74 years | A risk-based recommendation now and a routine one at 75 ([OQ-21](content/90-working-decisions.md#oq-21)) |
| Seasonal vaccine | The season the recommendation is for |
| Dates differ by product: COVID-19, next dose at 4 or 8 weeks | Which dates apply to which product ([OQ-20](content/90-working-decisions.md#oq-20)) |
| Risk-based and routine recommendations for MMR at 6 months | Both recommendations, each with its category, without appearing to conflict ([OQ-21](content/90-working-decisions.md#oq-21)) |

Examples still needed include unknown vaccine codes, partial and blocked
results, recommendation categories, and guidance that differs by jurisdiction.

---

# Appendix: Working Decisions and Open Questions

A working decision is the current position for discussion, not a final or
approved decision. Each one records where it came from, so it can be
revisited. IDs are kept stable. A resolved question moves to
[Resolved questions](#resolved-questions), keeping its ID and what resolved it.

## Working decisions {#decisions}

> **Changed in v0.6.0 (WD-25, WD-26), feedback wanted:** New WD-25 (forecast dates are not over-interpreted) and WD-26 (evaluation counts doses toward current recommendations, not past practice). From web guide comments.

| ID | Working decision | Basis |
|---|------------------|---------|
| WD-1 | This Topic Reference is the single maintained source for the topic. The ImmDS + HALO FHIR IG working draft will become one of its products. | Project direction, November 2026 |
| WD-2 | The interaction is stateless. The engine evaluates only what the current request contains. | ImmDS 1.0.0; scope statement |
| WD-3 | Leaving out a Contextual Condition means unknown, not No, as defined by topic 7. | Topic 7 |
| WD-4 | The requesting system asserts Contextual Conditions. The engine does not retrieve, infer, or interpret them from medical records. | Scope statement; February 2026 narrative draft |
| WD-5 | One whole Knowledge Base is applied per request, and the response names it. Combinations of Guidance Sources are published by the engine as their own Knowledge Bases. | February 2026 narrative draft; topic 7 |
| WD-6 | Capability discovery is separate from the per-request support report. | Capability and transparency concept, 2025 |
| WD-7 | Releases carry unresolved design choices openly rather than wait for a complete specification. The community corrects the content. | Project direction, November 2026 |
| WD-8 | Scope follows the "Latest Proposed Language" on the HL7 Public Health Immunization Decision Support page. PSS-2764 is not being revised; this Topic Reference states the scope. | HL7 Public Health, 3 September 2026; project direction, November 2026 |
| WD-9 | FHIR R6 is the target. There is no requirement for backward compatibility with ImmDS 1.0.0 on R4. An R4 back-port would be proposed later only if needed. Resolves OQ-4 and OQ-11. | Meetings of 3 and 17 September and 29 October 2026; project direction, November 2026 |
| WD-10 | HALO is implemented as Contextual Conditions, defined by topic 7. This topic defines how conditions are exchanged in FHIR and how an engine reports support for them. | Topic 7 WD-5 and WD-6 |
| WD-11 | This topic defines the Guidance Source (formerly Schedule Authority) and Knowledge Base, because the interface selects, applies, and reports them whether or not Contextual Conditions are sent. Topic 7 defines the terminology steward and maps the four roles of earlier sources to these three. Resolves OQ-2. | Project direction, November 2026; topic 7 WD-10 |
| WD-12 | A date that matters to a condition is sent as its own date-valued condition, not in `Observation.effective[x]`. Resolves OQ-10. | Topic 7 WD-8 |
| WD-13 | Results are organized by target disease. Target disease is always given and may repeat, one disease per repeat. "Vaccine group" is not used. The vaccine code is given only for a specific vaccine. | Meeting of 17 September 2026; FHIR-58655, FHIR-58952 |
| WD-14 | Forecast status gets a standardized code set. Forecast reason stays more open and may carry several codes, such as a standard code with a legacy one. | Meeting of 3 September 2026 |
| WD-15 | Needs met today with extensions are proposed as changes to the base FHIR resources. | Meeting of 3 September 2026; change requests listed in the FHIR chapter |
| WD-16 | Testing platforms are first-class requesting systems. Testing and validation is one of the two primary use cases. | Scope statement |
| WD-17 | Questionnaires are optional extras that an engine may publish. They are not part of the forecast request. | February 2026 narrative draft; meeting of 29 October 2026 |
| WD-18 | CDS Hooks is complementary. Calling CDS from EHR workflow, and gathering patient data from other systems, are outside this interface. | 2025 CDS Hooks comparison; meeting of 29 October 2026 |
| WD-19 | SITT FITS, formerly NIST FITS and now maintained by Prometheus Computing, is the primary target testing platform. It is expected to test how CDS engines support HALO through Contextual Conditions. Earlier NIST R4 work is treated as history. | Project direction, November 2026; NIST Health IT Program transition |
| WD-20 | "Schedule Authority" is renamed "Guidance Source": the organization or recommending body whose clinical guidance informs the CDS evaluation or recommendation. It may be a national body or a local policy. The interface records which Guidance Source is behind a result and does not judge whether a source is authoritative. Resolves OQ-1. | Community comments on OQ-1, November and December 2026; project direction, December 2026 |
| WD-21 | A Knowledge Base is a named, complete rule set as it actually sits in the engine, including local configuration. The interface does not define its contents or structure, how it turns guidance into results, or how it differs from published guidance or any starting point. Engines document that by other means, and may publish more detail. Resolves OQ-22. | Meeting of 12 November 2026; project direction, December 2026 |
| WD-22 | A request may name a Knowledge Base and a version. Without a Knowledge Base, the engine applies its default; without a version, that Knowledge Base's default version, usually the latest. Engines may offer several Knowledge Bases and versions but are not required to, and requesting systems need not know them all. | Meeting of 12 November 2026; current engine practice; project direction, December 2026 |
| WD-23 | The interface may give a Knowledge Base a way to state named requirements an engine must meet, and an engine a way to say which it meets. It does not define the requirements; they are defined and published separately, for example by a Guidance Source. | Community comments on OQ-5, November 2026; project direction, December 2026 |
| WD-24 | Selecting a Knowledge Base sets responsibilities on both sides. An engine can report and describe each Knowledge Base it offers and what it supports, including the code systems it uses for vaccines and Contextual Conditions. The engine must meet the Knowledge Base's requirements; the requesting system must send what the Knowledge Base understands, for example CVX codes where it uses CVX. How this is described is open (OQ-30). | Web guide comments on Knowledge Bases, December 2026; project direction, December 2026 |
| WD-25 | A recommendation's earliest and recommended dates may be the first dates the Knowledge Base allows, which can be in the past, or the assessment date. Both are acceptable. A requesting system should not read a past date as evidence that the patient could or should have been vaccinated then, so engines need not assert what they have no evidence for. | Web guide comments on condition effects, December 2026; project direction, December 2026 |
| WD-26 | Dose evaluation says whether a dose counts toward the current recommendation, given what the request contains. It does not judge whether a past dose was given correctly, which would need the conditions that applied when it was given. The request carries only conditions that apply now. | Web guide comments on scope, December 2026; earlier meetings; project direction, December 2026 |
<!-- CONFIRM: Topic 7 (CDS Contextual Conditions) still uses "Schedule Authority" and links here for its definition. Once WD-20 is settled, update topic 7 to use "Guidance Source". -->

## Open questions {#open-questions}

> **Changed in v0.6.0 (OQ-14, OQ-16, OQ-17, OQ-24, OQ-27, OQ-28, OQ-29, OQ-31, OQ-32, OQ-33), feedback wanted:** OQ-14 and OQ-28 split, adding OQ-32 and OQ-33; OQ-16, OQ-24, OQ-29 reworded to the group's question; OQ-17 linked; OQ-27 notes ICE; new OQ-31. From web guide comments.

| ID | Question | Context | Status |
|---|-----------|-----------|-----|
| OQ-3 | Should the operation keep the name `$immds-forecast` or use `$immds-halo-forecast`? | With no compatibility requirement (WD-9), the choice is about what the name signals. | Open |
| OQ-5 | How are Knowledge Bases and their versions identified, requested, and named in the response? | Identifiers are local to each engine (WD-21), and parameters are placeholders. To settle: a consistent convention for names and version identifiers; provenance; how an older version is requested; a status for each version; and whether a response warns when the version used is not the latest. Supporting older versions is allowed, not required (WD-22). Discussed at the meeting of 12 November 2026. | Open |
| OQ-6 | Where is the Guidance Source recorded: on the Knowledge Base, on each recommendation, or both? As an organization or as a code? | FHIR records it in the `authority` element; FHIR-56989, FHIR-56990, FHIR-57247. The element's name could also change. Concern about confusing readers with the same information in several places. Raised 29 October 2026. Codes for Guidance Sources are proposed by CDS Schedule Source (topic 25). | Open |
| OQ-7 | What is the minimum support report, and how does a requesting system tell complete, partial, and blocked results apart? | `OperationOutcome` alone, or with a response-level status. Draft list of message types. | Open |
| OQ-8 | How is capability discovery delivered? | A dedicated operation, or published artifacts with an index. | Open |
| OQ-9 | How is recommendation category represented in FHIR, and who governs its values? | A LOINC concept has been proposed for HL7 v2. The ICE working model (December 2026) uses Routine, Shared Clinical Decision-Making, Risk-Based, and If Protection Desired. | Open |
| OQ-12 | Which examples are needed before broad implementation review? | See the example list in the FHIR chapter, which now includes one example per clinical determination from the ICE working model. | Open |
| OQ-13 | How does a recommendation for a particular target disease point to the rule behind it? | A URL, or a reference to a `PlanDefinition`, `Library`, or `DeviceDefinition`. Raised 17 September and 1 October 2026. | Open |
| OQ-14 | What are the standard forecast status values, and where are they published? | "Conditional" is in use but not in the LOINC list. Values could be hosted at hl7.org. The ICE working model replaces Conditional with a separate risk-based recommendation when conditions are reported; without patient-specific conditions, Conditional remains relevant. "Not available" is now OQ-32. | Open |
| OQ-15 | How is a season associated with an evaluation or recommendation, and how are seasons identified so the association is unambiguous? | Raised 17 September 2026; FHIR-59487, FHIR-59488. A group may be convened on seasons. | Open |
| OQ-16 | Can the change requests be fast-tracked? | Raised 1 October 2026. Whether to stay conformant with the current R6 incubator or build to where the change requests are heading is each implementer's decision, not this group's. | Open |
| OQ-17 | Should there be a standard format for exchanging test cases between testing tools, and how are relative dates represented? | Notes on the [HL7 Public Health Immunization Decision Support](https://confluence.hl7.org/spaces/PHWG/pages/230556918/Immunization+Decision+Support) page. | Open |
| OQ-18 | How should this work align with the European Vaccination CDS guide (EUVABECO)? | Similar functions, including a questionnaire for patient context. | Open |
| OQ-19 | How should vaccine codes be reported as recognized, not evaluated, or unknown, in discovery and in each response? | Proposed in the 2025 difference summary and the capability concept. Related to Knowledge Base requirements and to describing what each Knowledge Base supports (WD-24, OQ-30). | Open |
| OQ-20 | When the dates differ by vaccine product or series pathway, does the engine return separate recommendations or one recommendation with several date sets? How are product, pathway, and dates linked? | COVID-19 and MenB examples. Relates to WD-13 (vaccine code only for a specific vaccine) and to series (FHIR-59486). Raised in community comments, November 2026. | Open |
| OQ-21 | When several recommendations for one target disease differ by recommendation category, how does the requesting system tell them apart? Must the category be present in that case? | MMR example for a 6-month-old: a conditional risk-based recommendation and a future routine one. The ICE working model adds RSV for an adult aged 50 to 74 with chronic heart disease, and lists several recommendations per target disease as an output need. Relates to OQ-9. Raised in community comments, November 2026. | Open |
| OQ-23 | Should a response identify the CDS engine, such as its product, version, and release, in addition to the Knowledge Base? If so, how? | Discussed by the group as useful, and distinct from the Knowledge Base and the Guidance Source. See Engine identity in the Knowledge Bases chapter. Raised in community comments, November 2026. | Open |
| OQ-24 | How are the submitted Contextual Conditions that were used, or that influenced a forecast, conveyed as part of the recommendation for that target disease? | The support report covers the whole response, and a condition may change the result for one target disease and not another. The ICE working model (December 2026) proposes returning them with each recommendation. Relates to WD-13 and OQ-13. Raised in community comments, November 2026. | Open |
| OQ-25 | What is the expected format of the support report? | OQ-7 asks what the report must contain. The September FHIR draft uses separate output parameters and `OperationOutcome`. Raised in community comments, November 2026. | Open |
| OQ-26 | Should Knowledge Bases be signed or attested, so a version can be verified and past decisions documented? | Raised at the meeting of 12 November 2026 as a supply chain concern. This interface does not define how a Knowledge Base is built (WD-21). Needs more discussion. | Open |
| OQ-27 | Should a recommendation carry the clinical determination a Contextual Condition led to? If so, from what code set? | The ICE working model (December 2026) proposes five: immunity, antigen contraindication, non-indication, vaccine product contraindication, and risk-based indication. See How Contextual Conditions affect a result. Relates to forecast reason (WD-14). ICE will likely convey the determination through a forecast reason. | Open |
| OQ-28 | How are contraindicated antigens carried in a recommendation? | The ICE working model lists antigens as target disease codes. FHIR has no element for contraindicated antigens. Contraindicated vaccine products are OQ-33. | Open |
| OQ-29 | If a recommendation carries supplemental guidance text, separate from its description, how is it represented? | Proposed by the ICE working model, to help interpret results and support clinical decisions. Whether to include it, and who writes it, is the implementer's decision. Relates to the clinician-facing parts of a response (Responsibilities). | Open |
| OQ-30 | How does an engine describe a Knowledge Base and what it supports, and how does a requesting system check that it can send what the Knowledge Base needs? | Working position in WD-24. Relates to Knowledge Base requirements (WD-23), recognized vaccine codes (OQ-19), and capability discovery (OQ-8). From web guide comments, December 2026. | Open |
| OQ-31 | How should Contextual Conditions be reported as supported, partly supported, or not supported, in discovery and in each response? | The counterpart of OQ-19 for conditions. Support can be partial: for some target diseases but not others, or for some uses, such as a contraindication, but not others, such as an indication for risk-based vaccination. From web guide comments, December 2026. | Open |
| OQ-32 | How does an engine convey that it does not forecast a particular target disease ("not available" or "not supported")? | Split from OQ-14. "Not available" is in use as a status but not in the LOINC list, and may belong in capability discovery instead. From web guide comments, December 2026. | Open |
| OQ-33 | How are contraindicated vaccine products carried in a recommendation? | Split from OQ-28. The ICE working model lists products as CVX codes. FHIR already has an element for contraindicated vaccine codes, which may be enough. From web guide comments, December 2026. | Open |
<!-- CONFIRM: OQ-17 links the HL7 Confluence page as a whole. Link the specific notes for the test case discussion if they have a more precise address. -->

## Resolved questions {#resolved-questions}

> **Changed in v0.6.0, feedback wanted:** Resolved questions moved here from Open questions, keeping their IDs. From web guide comments.

Questions resolved by a working decision. They keep their IDs, so earlier
links and comments still find them.

| ID | Question | Context | Resolution |
|---|-----------|-----------|-----|
| OQ-1 | Should "Schedule Authority" be renamed? | "Schedule" may be too narrow, and "authority" may suggest governance or legal power that does not exist. Names offered included Schedule Producer, Schedule Source, Recommending Body, Recommendation Source, and Guidance Source. The name is in use in topics 1 and 7. | Resolved by WD-20 |
| OQ-2 | How do this topic's roles, the Schedule Authority and the Knowledge Base, together with topic 7's terminology steward, map to the four roles of earlier sources (Code System, Publishing, Namespace, and CDS Authority)? | Wording clarified in community comments, November 2026. | Resolved by WD-11 |
| OQ-4 | Does the guide depend on the ImmDS 1.0.0 R4 guide? | | Resolved by WD-9 |
| OQ-10 | How does the FHIR binding handle condition dates? | | Resolved by WD-12 |
| OQ-11 | Which FHIR version? | | Resolved by WD-9 |
| OQ-22 | When a Knowledge Base is configured or modified locally, should the response identify the changes? If so, how should they be communicated? | A Knowledge Base may include jurisdictional or local adaptations. Relates to WD-5. Raised in community comments, November 2026. | Resolved by WD-21. See [Guidance and its implementation are not traced](content/02-knowledge-bases-and-capabilities.md#knowledge-base-not-traced). |

<!-- CONFIRM: The 12 November 2026 meeting (thread on OQ-5) raised that a deprecated Contextual Condition may need a way to name its replacement. That belongs to topic 7 (CDS Contextual Conditions); add it there so it is not lost. -->
