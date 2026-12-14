# Knowledge Bases, Engines, and Capabilities

## Knowledge Bases {#knowledge-bases}

Guidance Sources publish guidance. CDS engines run Knowledge Bases that put
that guidance into operation. Both are defined in
[Terms](01-service-interaction.md#terms). This section covers how they appear in
the interface.

```{mermaid}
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

<!-- anchor: one-knowledge-base -->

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

<!-- anchor: roles -->

**Roles.** This interface uses two roles, the Guidance Source and the
Knowledge Base ([WD-20](90-working-decisions.md#wd-20)). The Guidance Source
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
([WD-11](90-working-decisions.md#wd-11)).

<!-- anchor: authority-placement -->

<!-- changed v0.5.0 feedback: Added a pointer to CDS Schedule Source, which proposes codes for identifying Guidance Sources. From comments on Terms. -->

Where the Guidance Source is recorded is under discussion
([OQ-6](90-working-decisions.md#oq-6)). If it is recorded as a code, the
codes would come from
[CDS Schedule Source](https://immregistries.github.io/cds-schedule-source/latest/),
the topic that proposes how Guidance Sources are identified and tracked. FHIR currently records it in the
`authority` element, and allows at most one on `ImmunizationEvaluation` and on
`ImmunizationRecommendation`, at the resource level, as a reference to an
organization. Change requests propose allowing several, moving the
recommendation's `authority` down to each recommendation, and possibly
allowing a code rather than an organization reference (see
[FHIR change requests](04-fhir-and-testing.md#change-requests)). Nothing in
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
([WD-21](90-working-decisions.md#wd-21)). It says only that Knowledge Bases
exist, that each is named and versioned, and that a request can select one.

<!-- changed v0.5.0 feedback: New first item: selecting a Knowledge Base also selects the codes it understands for vaccines and Contextual Conditions. From comments on Knowledge Bases. -->

- **Its own codes.** A Knowledge Base understands vaccines and Contextual
  Conditions through particular code systems, such as CVX for vaccines and a
  Guidance Source's code system for conditions, and uses particular
  conditions. Selecting a Knowledge Base therefore also selects how the
  request must express vaccines and conditions, and which conditions can
  affect the result ([WD-24](90-working-decisions.md#wd-24)).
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

### Selecting a Knowledge Base {#knowledge-base-selection}

Many engines today offer one Knowledge Base in production and give no choice.
This interface lets an engine offer more than one Knowledge Base, and more
than one version of each, without requiring either
([WD-22](90-working-decisions.md#wd-22)).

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
([OQ-5](90-working-decisions.md#oq-5)). Whether Knowledge Bases should be
signed or attested is also open
([OQ-26](90-working-decisions.md#oq-26)).

<!-- changed v0.5.0 feedback: Added that a Knowledge Base's description and requirements place responsibilities on both the engine and the requesting system. From comments on Knowledge Bases. -->

### Knowledge Base requirements {#knowledge-base-requirements}

Community comments proposed that a Knowledge Base declare named requirements
an engine must meet to run it, for example `AGE_BASED_1_0_0`,
`RISK_BASED_1_0_0`, or `INTERNATIONAL_CODES_1_0_1`. An engine checks them to
decide whether it can support that Knowledge Base.

This interface would provide the mechanism: a place for a Knowledge Base to
state its requirements, and for an engine to say, through
[capability discovery](#capability-discovery), which ones it meets
([WD-23](90-working-decisions.md#wd-23)). It would not define the
requirements themselves. They would be defined and published separately, for
example by a Guidance Source or a national effort.

<!-- anchor: both-sides -->

Requirements are closely tied to declaring support for specific Contextual
Conditions and vaccine codes ([OQ-19](90-working-decisions.md#oq-19)). The
working position is that an engine can report and describe each Knowledge
Base it offers and what that Knowledge Base supports, and that this
description places responsibilities on both sides
([WD-24](90-working-decisions.md#wd-24)):

- **The engine** must meet the Knowledge Base's requirements to run it.
- **The requesting system** must be able to send what the Knowledge Base
  understands. If a Knowledge Base uses CVX codes for vaccines, the
  requesting system must send CVX codes. If it uses certain Contextual
  Conditions, its results can take them into account only if the requesting
  system supplies them.

What the description looks like, and how a requesting system checks it before
sending a request, is open ([OQ-30](90-working-decisions.md#oq-30)).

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
([OQ-13](90-working-decisions.md#oq-13)).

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
([OQ-23](90-working-decisions.md#oq-23)).

## Capability discovery {#capability-discovery}

A response's support report says what happened in one request. Capability
discovery lets a requesting system ask an engine what it supports in general,
before any patient data is sent. Keeping them apart stops the forecast response
from becoming overloaded
([WD-6](90-working-decisions.md#wd-6)).

<!-- changed v0.5.0 feedback: Code sets are now described for each Knowledge Base, so a requesting system knows what to send. From comments on Knowledge Bases. -->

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
  ([WD-24](90-working-decisions.md#wd-24));
- the target diseases each Knowledge Base forecasts, and the vaccines that
  count toward each;
- vaccine codes recognized, with a status for each: recognized but not a valid
  vaccine (such as a historical code), recognized but not evaluated, or
  evaluated and used in recommendations;
- concepts the engine does not handle at all, such as an engine that does not
  forecast rabies vaccine;
- Contextual Conditions recognized, with a status for each: ignored, used only
  to suggest missing context, or affecting results; and
- any `Questionnaire` resources the engine publishes for collecting
  conditions.

<!-- anchor: discovery-options -->

Two delivery patterns have been discussed: a dedicated operation that returns
everything in one bundle, and artifacts published at stable addresses
(`CapabilityStatement`, `ValueSet`, `ConceptMap`, `ObservationDefinition`) with
a light index. The September FHIR draft has only a basic `CapabilityStatement`
and one `ObservationDefinition` example. No design has been chosen
([OQ-8](90-working-decisions.md#oq-8)).
