# Evaluations and Recommendations

This chapter covers what the results say. The terms are defined in
[Terms](01-service-interaction.md#terms); the FHIR elements that carry them
are in [FHIR model](04-fhir-and-testing.md#fhir-model).

## Tiers of standardization {#tiers}

Not every element needs the same level of agreement. Discussion so far
suggests two tiers:

| Tier | Elements | Approach |
|---|---|---|
| Standardized | Target disease, forecast status, dose validity | A shared code set, ideally published at hl7.org, so any requesting system can act on the value without knowing the engine |
| Published by the Guidance Source or engine | Forecast reason, series, season, recommendation category, dose number | Codes defined by the Guidance Source or engine and published so they can be looked up. FHIR allows a standard code and a local code side by side in one element |

<!-- CONFIRM: The tier assignment of each element is a working proposal from the 17 September 2026 meeting. -->

<!-- changed v0.6.0 feedback: New paragraph: the interface defines how elements are sent; which ones to implement is the implementer's decision. From comments on OQ-29. -->

Much of what this chapter describes is optional or recommended rather than
required. The interface defines how an element is represented if it is
sent; which elements to implement is each implementer's decision.

## Organized by target disease {#target-disease}

<!-- anchor: target-disease-not-vaccine-group -->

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

<!-- anchor: status-vs-reason -->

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
  ([OQ-32](90-working-decisions.md#oq-32)).
- A contraindication should be traceable to its reason, for example
  "contraindicated", with the reason "allergy to neomycin".
- Long-standing reason code sets exist. Mapping them is a wider conversation.
  FHIR's ability to send several codes lets an engine send a standard code with
  its legacy one.
- There is concern about mixing the strength of a recommendation with what is
  recommended.

<!-- changed v0.6.0 feedback: Added that Conditional remains relevant when no patient-specific conditions are reported. From comments on forecast status. -->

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
recommendation ([OQ-14](90-working-decisions.md#oq-14)).

## Recommendation category {#recommendation-category}

Guidance Sources increasingly classify recommendations: routine,
risk-based, shared clinical decision-making, catch-up, mandatory by law, or
recommended but not mandatory. Without a way to send this classification,
systems may drop or downgrade recommendations that are valid but look
"optional".

<!-- changed v0.6.0 feedback: The category now reflects the Guidance Source's intent rather than being passed on unchanged, since turning guidance into rules can need interpretation. From comments on recommendation category. -->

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
([OQ-9](90-working-decisions.md#oq-9)).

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
([OQ-20](90-working-decisions.md#oq-20)).

**Different recommendation categories.** An engine may return several
recommendations for one target disease, each with a different recommendation
category and possibly different dates. For a 6-month-old, an engine such as
ICE could return two MMR recommendations: a risk-based one that applies now if
certain risk factors are present, and a routine one due at 12 months. Both can
be useful together. Here the recommendation category is what tells the two
apart, which strains the point above that category is optional
([OQ-21](90-working-decisions.md#oq-21)).

The ICE working model gives a second example. For an unvaccinated patient
aged 50 to 74 with chronic heart disease, the engine would return two RSV
recommendations: a risk-based one, recommended now, naming the condition that
led to it; and a routine one, recommended in the future at age 75. Today the
same engine returns a single recommendation with the status Conditional and a
high-risk reason. The model lists support for several recommendations for
one target disease, each with its own category or immunization pathway, as
an output need.

<!-- changed v0.6.0 feedback: Added the two ways several recommendations can relate: both apply, or alternative pathways. From comments on this section. -->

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
([WD-4](90-working-decisions.md#wd-4)); the determination is what the engine
concludes from it by applying the Knowledge Base. Whether a response should
carry the determination, and from what code set, is open
([OQ-27](90-working-decisions.md#oq-27)).

<!-- changed v0.6.0 feedback: New paragraph: most often a submitted condition has no effect on a given target disease. From comments on this section. -->

Often a submitted condition has no effect on a given target disease. This is
probably the most common case: a condition that matters for one target
disease is irrelevant to most others. The recommendation for that target
disease is then the same as it would be without the condition, and carries
no determination. A condition can therefore change the result for one target
disease and have no effect on another, which a support report for the whole
response does not show ([OQ-24](90-working-decisions.md#oq-24)).

<!-- anchor: condition-effects-output -->

**Output the model proposes.** Beyond status and reason, a recommendation
would carry:

- its [recommendation category](#recommendation-category), such as routine,
  shared clinical decision-making, risk-based, or if protection is desired;
- the Contextual Conditions that contributed to it, in the codes of the
  Knowledge Base applied ([OQ-24](90-working-decisions.md#oq-24));
- the clinical determination they led to;
- the contraindicated antigens or vaccine products, where there are any
  ([OQ-28](90-working-decisions.md#oq-28));
- supplemental guidance: narrative text to help interpret the result and
  support clinical decisions ([OQ-29](90-working-decisions.md#oq-29)); and
- where needed, more than one recommendation for a target disease (see
  [More than one recommendation](#multiple-recommendations)).

<!-- anchor: condition-effects-examples -->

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
[Representing condition effects](04-fhir-and-testing.md#condition-effects-fhir).

<!-- anchor: condition-effects-dates -->

<!-- changed v0.6.0 feedback: New paragraph and WD-25: either the earliest date the Knowledge Base allows or the assessment date is acceptable, and a past date should not be over-interpreted. From comments on forecast dates. -->

**Forecast dates.** A condition is asserted as applying when the request is
made; the request does not say when it began
([WD-2](90-working-decisions.md#wd-2)). For a recommendation, including one
a condition leads to, the earliest and recommended dates may be the first
dates the Knowledge Base allows, which can be in the past, or the assessment
date. For a 70-year-old with an indication for risk-based RSV vaccination,
that is either the patient's 50th birthday or the assessment date. Either
way, the patient is due now. The working position is that both are
acceptable, and that a requesting system should not read a past date as
evidence that the patient could or should have been vaccinated then
([WD-25](90-working-decisions.md#wd-25)). A comment suggested always using
the assessment date for a risk-based recommendation, so that a response does
not imply the condition applied in the past.

<!-- anchor: condition-effects-evaluation -->

<!-- changed v0.6.0 feedback: New paragraph and WD-26: dose evaluation says whether a dose counts toward the current recommendation, not whether it was given correctly. From comments on dose evaluation. -->

**Dose evaluation.** Conditions can also affect whether a past dose counts.
Evaluation in this interface says whether a dose counts toward the current
recommendation, given what the request contains. It does not judge whether
the dose was given correctly at the time
([WD-26](90-working-decisions.md#wd-26)). That would need to know which
conditions applied when each dose was given, and a request says only which
apply now. For example, an MMR dose given ten days before the first birthday
during a measles outbreak is evaluated against the conditions sent with the
request. If the outbreak condition no longer applies, the dose may not count
toward the routine series. Sending conditions that applied in the past would
solve this, but is too complex a requirement for this interface.

## Series, season, and doses remaining {#series-and-season}

<!-- anchor: series -->

**Series.** Knowing which series an engine selected helps trace both
evaluations and recommendations. FHIR carries series as a string; change
requests propose a coded concept.

<!-- anchor: season -->

**Season.** For seasonal vaccines, a requesting system may want to know which
season a dose was evaluated in and which season a recommendation is for. This
is supporting context that helps clinicians and patients understand a
recommendation, not something a decision depends on. At
least one engine sends this in extensions today. Change requests propose adding
season to both resources. How seasons are named is open
([OQ-15](90-working-decisions.md#oq-15)).

<!-- anchor: doses-remaining -->

**Doses remaining.** Users asked for the number of doses left in the series. A
new element has been proposed.

## Support report and messages {#support-report}

Each response says what the engine did and did not consider:

- Contextual Conditions used, ignored, unsupported, or invalid (see
  [Contextual Conditions in the request](01-service-interaction.md#contextual-conditions));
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
blocked one is open ([OQ-7](90-working-decisions.md#oq-7)). So is
the expected format of the support report
([OQ-25](90-working-decisions.md#oq-25)). When a submitted condition
is used or influences a forecast, it might also be returned with the
recommendation for that target disease, not only in the support report
([OQ-24](90-working-decisions.md#oq-24)).

The ICE working model proposes exactly that: each recommendation names the
conditions that contributed to it and the clinical determination they led to
(see [How Contextual Conditions affect a result](#condition-effects)). The
support report would still cover every submitted condition, including those
that changed nothing.
