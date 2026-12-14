# Service Interaction

## The interaction at a glance

A requesting system sends one stateless request. The CDS engine evaluates it
against one Knowledge Base and returns the results. Nothing is remembered
between requests.

```{mermaid}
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

<!-- row-anchors -->
<!-- changed v0.5.0 feedback rows=T-14,T-15,T-18: T-14 links CDS Schedule Source for Guidance Source codes. T-15 adds the codes a Knowledge Base understands. New T-18, Clinical determination, from HLN Consulting's ICE working model. -->

| ID | Term | Working definition |
|---|---|---|
| T-1 | **Requesting system** | The system that assembles the patient information and asks for evaluations and recommendations: an IIS, EHR, pharmacy system, public health application, CDS Hooks service, or testing platform. |
| T-2 | **CDS engine** | The service that evaluates the request against a Knowledge Base and returns evaluations and recommendations. Also called a forecaster. It is identified separately from the Knowledge Base and the Guidance Source. See [Engine identity](02-knowledge-bases-and-capabilities.md#engine-identity). |
| T-3 | **Testing platform** | A requesting system that sends test cases and compares the engine's results with expected outcomes. |
| T-4 | **Assessment date** | The date for which the evaluation and forecast are calculated. It is normally today, and may be another date for testing or review. Contextual Conditions are asserted as applying on this date. |
| T-5 | **Immunization history** | The vaccination events supplied in the request, as recorded. |
| T-6 | **Evaluated history** | The immunization history after the engine has judged each dose against the guidance, expressed as dose evaluations. |
| T-7 | **Dose evaluation** | The engine's judgment of one supplied dose for one target disease: for example valid, not valid, or valid but not counted toward the series, with a reason. |
| T-8 | **Recommendation** | The engine's patient-specific forecast for one target disease, or for one vaccine where a specific vaccine is recommended: status, reason, dates, and related details. |
| T-9 | **Target disease** | The disease a dose or recommendation protects against. It is the organizing key of a recommendation, replacing the undefined idea of a "vaccine group" ([WD-13](90-working-decisions.md#wd-13)). |
| T-10 | **Forecast status** | Where the patient stands for a target disease, such as due, overdue, complete, or not recommended. Proposed as a standardized code set ([WD-14](90-working-decisions.md#wd-14)). |
| T-11 | **Forecast reason** | Why that status applies to this patient, such as a contraindication or a risk condition. More open than status, and may carry several codes. |
| T-12 | **Recommendation category** | How the Guidance Source classifies the recommendation, such as routine, risk-based, shared clinical decision-making, or mandatory. It is not patient-specific. See [Recommendation category](03-evaluations-and-recommendations.md#recommendation-category). |
| T-13 | **Contextual Condition** | A coded, neutral fact about the patient's circumstances that may affect a recommendation. Defined by [topic 7](https://immregistries.github.io/contextual-conditions/latest/). HALO factors are Contextual Conditions. |
| T-14 | **Guidance Source** | The organization or recommending body whose clinical guidance informs the CDS evaluation or recommendation, such as a national advisory committee or a health department's own policy. It decides which factors affect its guidance and defines the Contextual Conditions its guidance needs, as described by [topic 7](https://immregistries.github.io/contextual-conditions/latest/#authorities), which still calls it a Schedule Authority. Formerly called Schedule Authority here ([WD-20](90-working-decisions.md#wd-20)). Codes that identify Guidance Sources are proposed by [CDS Schedule Source](https://immregistries.github.io/cds-schedule-source/latest/). See [Knowledge Bases](02-knowledge-bases-and-capabilities.md#knowledge-bases). |
| T-15 | **Knowledge Base** | A named, versioned, complete rule set that a requesting system can select, as it actually sits in the engine. It puts into operation guidance from one or more Guidance Sources, together with any jurisdictional or local configuration. It understands particular code systems for vaccines and Contextual Conditions ([WD-24](90-working-decisions.md#wd-24)). This interface does not define its contents. A CDS engine applies one Knowledge Base per request. See [Knowledge Bases](02-knowledge-bases-and-capabilities.md#knowledge-bases). |
| T-16 | **Support report** | The part of a response that says which submitted conditions and vaccine codes the engine used, ignored, did not support, or found invalid. |
| T-17 | **Capability discovery** | Asking an engine what it supports, such as its Knowledge Bases, code sets, and versions, before sending patient data. See [Capability discovery](02-knowledge-bases-and-capabilities.md#capability-discovery). |
| T-18 | **Clinical determination** | Proposed: what a Contextual Condition led to in a result, such as immunity, an antigen or vaccine product contraindication, a non-indication, or a risk-based indication. The engine reaches it by applying the Knowledge Base; the requesting system asserts only the condition. See [How Contextual Conditions affect a result](03-evaluations-and-recommendations.md#condition-effects) ([OQ-27](90-working-decisions.md#oq-27)). |

<!-- CONFIRM: These definitions are first drafts for the 12 November 2026 discussion. Expect them to change. -->

## Responsibilities {#responsibilities}

<!-- anchor: requester-responsibility -->

<!-- changed v0.5.0 feedback: Added that the requesting system sends information in the codes the selected Knowledge Base understands. From comments on Knowledge Bases. -->

**The requesting system** supplies the best patient information it has:
demographics, immunization history, and any known Contextual Conditions. It
sends them in the codes the selected Knowledge Base understands, such as CVX
for vaccines where the Knowledge Base uses CVX
([WD-24](90-working-decisions.md#wd-24)). It decides how that information is
gathered. It is responsible for reading the
support report and accounting for anything the engine did not consider.

<!-- anchor: engine-responsibility -->

<!-- changed v0.5.0 feedback: Added that the engine must be able to run the Knowledge Base it applies. From comments on Knowledge Bases. -->

**The CDS engine** must be able to run the Knowledge Base it applies, and
produces results only from the request. It does not
retrieve data from other systems, interpret medical records, infer missing
information, or keep patient data between requests. It reports what it did
and did not consider, because safety comes from making limits visible, not
from assuming the engine handles everything.

<!-- anchor: clinician-responsibility -->

**Clinicians and programs** remain responsible for decisions. Most of a
response is structured data for downstream systems, not something to show a
clinician as it is. Some parts, such as a recommendation's narrative
description, are written to be shown to clinicians.

## Request {#request}

<!-- row-anchors -->

| ID | Input | Purpose | Status |
|---|---|---|---|
| REQ-1 | Assessment date | The date the forecast is calculated for | Required |
| REQ-2 | Patient | Date of birth is the minimum; other demographics are optional | Required |
| REQ-3 | Immunizations | The immunization history | Zero or more |
| REQ-4 | Contextual Conditions | Asserted facts beyond demographics and history | Zero or more |
| REQ-5 | Knowledge Base and version | Selects one Knowledge Base the engine offers, and optionally its version | Optional. Without it, the engine's default Knowledge Base; without a version, that Knowledge Base's default version, usually the latest ([WD-22](90-working-decisions.md#wd-22)) |

## Response {#response}

<!-- row-anchors -->
<!-- changed v0.5.0 feedback rows=RES-8: New proposed output from HLN Consulting's ICE working model: the conditions that affected each recommendation and what they led to. -->

| ID | Output | Purpose |
|---|---|---|
| RES-1 | Dose evaluations | One per supplied dose and target disease |
| RES-2 | Recommendations | The patient-specific forecast |
| RES-3 | Knowledge Base used | The rule set and version actually applied |
| RES-4 | Engine identity | Proposed: the engine, version, and release that produced the result ([OQ-23](90-working-decisions.md#oq-23)) |
| RES-5 | Support report | Submitted conditions and vaccine codes used, ignored, unsupported, or invalid |
| RES-6 | Additional context suggested | Conditions the engine could use if they were supplied |
| RES-7 | Messages | Informational notes, warnings, partial results, and blocking errors |
| RES-8 | Condition effects | Proposed: for each recommendation, the Contextual Conditions that affected it and the clinical determination they led to. See [How Contextual Conditions affect a result](03-evaluations-and-recommendations.md#condition-effects) ([OQ-24](90-working-decisions.md#oq-24), [OQ-27](90-working-decisions.md#oq-27)) |

Results are temporary. They apply to the request that produced them and are
replaced by the next evaluation, not updated in place. A requesting system may
keep them for its own audit or legal reasons, which is outside this interface.

## Contextual Conditions in the request {#contextual-conditions}

<!-- anchor: cc-boundary -->

What a Contextual Condition is, including datatypes, the meaning of absence,
evaluation dates, and who defines conditions, belongs to
[topic 7](https://immregistries.github.io/contextual-conditions/latest/).
That topic leaves three things to this interface. This section covers them.

```{mermaid}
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

1. **How conditions travel.** Each asserted condition is sent as a coded fact
   with a value. The condition is identified by its Guidance Source's code
   system. Only asserted conditions are sent. The FHIR representation is in
   [FHIR model](04-fhir-and-testing.md#fhir-model).
2. **How support is declared.** See
   [Capability discovery](02-knowledge-bases-and-capabilities.md#capability-discovery).
3. **How support is reported.** Each response says, for every submitted
   condition, whether the selected Knowledge Base used it, ignored it, does not
   support it, or found it invalid. "Unsupported" does not mean wrong. It means
   the engine could not act on it and the requesting system must consider it
   another way. These states are defined in topic 7's
   [distinct input states](https://immregistries.github.io/contextual-conditions/latest/#distinct-input-states).

<!-- anchor: suggested-context -->

An engine may also return **additional context suggested**: conditions it
could use if they were supplied. A broad condition such as "planning
international travel" may lead an engine to suggest more specific ones, such
as destination or departure date. The requesting system chooses whether to
gather them and resubmit. The engine does not know or care which pattern the
caller follows; each request stands alone.

<!-- anchor: questionnaire -->

**Questionnaires are optional extras.** An engine may publish a FHIR
`Questionnaire` whose answers map directly to the Contextual Conditions it
supports, so that requesting systems can reuse the questions to collect
information from patients or clinicians. The forecast request itself carries
conditions, not questionnaire responses.
