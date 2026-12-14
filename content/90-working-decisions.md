# Appendix: Working Decisions and Open Questions

A working decision is the current position for discussion, not a final or
approved decision. Each one records where it came from, so it can be
revisited. IDs are kept stable. A resolved question stays listed with what
resolved it.

## Working decisions {#decisions}

<!-- row-anchors -->
<!-- changed v0.5.0 feedback rows=WD-24: New WD-24, from comments on Knowledge Bases: a Knowledge Base sets what both the engine and the requesting system must support. -->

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
<!-- CONFIRM: Topic 7 (CDS Contextual Conditions) still uses "Schedule Authority" and links here for its definition. Once WD-20 is settled, update topic 7 to use "Guidance Source". -->

## Open questions {#open-questions}

<!-- row-anchors -->
<!-- changed v0.5.0 feedback rows=OQ-6,OQ-9,OQ-12,OQ-14,OQ-19,OQ-21,OQ-24,OQ-27,OQ-28,OQ-29,OQ-30: HLN's ICE working model: OQ-9, 12, 14, 21, 24 updated; new OQ-27 to OQ-29. Comments on Knowledge Bases: OQ-6 and OQ-19 updated; new OQ-30. -->

| ID | Question | Context | Status |
|---|-----------|-----------|-----|
| OQ-1 | Should "Schedule Authority" be renamed? | "Schedule" may be too narrow, and "authority" may suggest governance or legal power that does not exist. Names offered included Schedule Producer, Schedule Source, Recommending Body, Recommendation Source, and Guidance Source. The name is in use in topics 1 and 7. | Resolved by WD-20 |
| OQ-2 | How do this topic's roles, the Schedule Authority and the Knowledge Base, together with topic 7's terminology steward, map to the four roles of earlier sources (Code System, Publishing, Namespace, and CDS Authority)? | Wording clarified in community comments, November 2026. | Resolved by WD-11 |
| OQ-3 | Should the operation keep the name `$immds-forecast` or use `$immds-halo-forecast`? | With no compatibility requirement (WD-9), the choice is about what the name signals. | Open |
| OQ-4 | Does the guide depend on the ImmDS 1.0.0 R4 guide? | | Resolved by WD-9 |
| OQ-5 | How are Knowledge Bases and their versions identified, requested, and named in the response? | Identifiers are local to each engine (WD-21), and parameters are placeholders. To settle: a consistent convention for names and version identifiers; provenance; how an older version is requested; a status for each version; and whether a response warns when the version used is not the latest. Supporting older versions is allowed, not required (WD-22). Discussed at the meeting of 12 November 2026. | Open |
| OQ-6 | Where is the Guidance Source recorded: on the Knowledge Base, on each recommendation, or both? As an organization or as a code? | FHIR records it in the `authority` element; FHIR-56989, FHIR-56990, FHIR-57247. The element's name could also change. Concern about confusing readers with the same information in several places. Raised 29 October 2026. Codes for Guidance Sources are proposed by CDS Schedule Source (topic 25). | Open |
| OQ-7 | What is the minimum support report, and how does a requesting system tell complete, partial, and blocked results apart? | `OperationOutcome` alone, or with a response-level status. Draft list of message types. | Open |
| OQ-8 | How is capability discovery delivered? | A dedicated operation, or published artifacts with an index. | Open |
| OQ-9 | How is recommendation category represented in FHIR, and who governs its values? | A LOINC concept has been proposed for HL7 v2. The ICE working model (December 2026) uses Routine, Shared Clinical Decision-Making, Risk-Based, and If Protection Desired. | Open |
| OQ-10 | How does the FHIR binding handle condition dates? | | Resolved by WD-12 |
| OQ-11 | Which FHIR version? | | Resolved by WD-9 |
| OQ-12 | Which examples are needed before broad implementation review? | See the example list in the FHIR chapter, which now includes one example per clinical determination from the ICE working model. | Open |
| OQ-13 | How does a recommendation for a particular target disease point to the rule behind it? | A URL, or a reference to a `PlanDefinition`, `Library`, or `DeviceDefinition`. Raised 17 September and 1 October 2026. | Open |
| OQ-14 | What are the standard forecast status values, and where are they published? | "Conditional" and "Not available" are in use but not in the LOINC list. "Not available" may belong in capability discovery instead. Values could be hosted at hl7.org. The ICE working model replaces Conditional with a separate risk-based recommendation. | Open |
| OQ-15 | How is a season associated with an evaluation or recommendation, and how are seasons identified so the association is unambiguous? | Raised 17 September 2026; FHIR-59487, FHIR-59488. A group may be convened on seasons. | Open |
| OQ-16 | Should implementers stay conformant with the current R6 incubator, or build to where the change requests are heading? Can the change requests be fast-tracked? | Raised 1 October 2026. | Open |
| OQ-17 | Should there be a standard format for exchanging test cases between testing tools, and how are relative dates represented? | Notes on the HL7 Public Health Immunization Decision Support page. | Open |
| OQ-18 | How should this work align with the European Vaccination CDS guide (EUVABECO)? | Similar functions, including a questionnaire for patient context. | Open |
| OQ-19 | How should vaccine codes be reported as recognized, not evaluated, or unknown, in discovery and in each response? | Proposed in the 2025 difference summary and the capability concept. Related to Knowledge Base requirements and to describing what each Knowledge Base supports (WD-24, OQ-30). | Open |
| OQ-20 | When the dates differ by vaccine product or series pathway, does the engine return separate recommendations or one recommendation with several date sets? How are product, pathway, and dates linked? | COVID-19 and MenB examples. Relates to WD-13 (vaccine code only for a specific vaccine) and to series (FHIR-59486). Raised in community comments, November 2026. | Open |
| OQ-21 | When several recommendations for one target disease differ by recommendation category, how does the requesting system tell them apart? Must the category be present in that case? | MMR example for a 6-month-old: a conditional risk-based recommendation and a future routine one. The ICE working model adds RSV for an adult aged 50 to 74 with chronic heart disease, and lists several recommendations per target disease as an output need. Relates to OQ-9. Raised in community comments, November 2026. | Open |
| OQ-22 | When a Knowledge Base is configured or modified locally, should the response identify the changes? If so, how should they be communicated? | A Knowledge Base may include jurisdictional or local adaptations. Relates to WD-5. Raised in community comments, November 2026. | Resolved by WD-21 |
| OQ-23 | Should a response identify the CDS engine, such as its product, version, and release, in addition to the Knowledge Base? If so, how? | Discussed by the group as useful, and distinct from the Knowledge Base and the Guidance Source. See Engine identity in the Knowledge Bases chapter. Raised in community comments, November 2026. | Open |
| OQ-24 | When a submitted Contextual Condition is used or influences a forecast, should it be returned with the recommendation for that target disease, in addition to the support report? | The support report covers the whole response. The ICE working model (December 2026) proposes returning them with each recommendation. Relates to WD-13 and OQ-13. Raised in community comments, November 2026. | Open |
| OQ-25 | What is the expected format of the support report? | OQ-7 asks what the report must contain. The September FHIR draft uses separate output parameters and `OperationOutcome`. Raised in community comments, November 2026. | Open |
| OQ-26 | Should Knowledge Bases be signed or attested, so a version can be verified and past decisions documented? | Raised at the meeting of 12 November 2026 as a supply chain concern. This interface does not define how a Knowledge Base is built (WD-21). Needs more discussion. | Open |
| OQ-27 | Should a recommendation carry the clinical determination a Contextual Condition led to? If so, from what code set? | The ICE working model (December 2026) proposes five: immunity, antigen contraindication, non-indication, vaccine product contraindication, and risk-based indication. See How Contextual Conditions affect a result. Relates to forecast reason (WD-14). | Open |
| OQ-28 | How are contraindicated antigens and contraindicated vaccine products carried in a recommendation? | The ICE working model lists antigens as target disease codes and products as CVX codes. FHIR has an element for contraindicated vaccine codes but none for antigens. | Open |
| OQ-29 | Should a recommendation carry supplemental guidance text, separate from its description? Who writes it: the Guidance Source, the Knowledge Base, or the engine? | Proposed by the ICE working model, to help interpret results and support clinical decisions. Relates to the clinician-facing parts of a response (Responsibilities). | Open |
| OQ-30 | How does an engine describe a Knowledge Base and what it supports, and how does a requesting system check that it can send what the Knowledge Base needs? | Working position in WD-24. Relates to Knowledge Base requirements (WD-23), recognized vaccine codes (OQ-19), and capability discovery (OQ-8). From web guide comments, December 2026. | Open |

<!-- CONFIRM: The 12 November 2026 meeting (thread on OQ-5) raised that a deprecated Contextual Condition may need a way to name its replacement. That belongs to topic 7 (CDS Contextual Conditions); add it there so it is not lost. -->
