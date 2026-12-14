# Executive Summary

::: {.status-notice}
**Version 0.5.0: working preview for community reaction.**

This is a working draft, not a standard, approved specification, ballot
artifact, or clinical guidance. It gathers in one place what the Immunization
CDS (ImmDS + HALO) work has proposed and discussed so far, so the community can
correct it. It is unfinished. Disagreements and open questions are left visible
on purpose, in [Working Decisions](90-working-decisions.md#working-decisions).

Corrections are welcome as comments on the published page, as GitHub issues,
or in the
[topic 1 meetings](https://informatics.immregistries.org/hub/es/topic/1).
:::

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

<!-- changed v0.5.0 feedback: New paragraph. From HLN Consulting's ICE working model: reporting how Contextual Conditions affected a result. From comments on Knowledge Bases: both sides' responsibilities. -->

Each response names the Knowledge Base the engine applied and reports which
submitted conditions it used. Version 0.5.0 adds a proposal from the team
behind the ICE engine for reporting how conditions changed a result, such as a
contraindication or a risk-based indication. It also adds the working position
that a Knowledge Base sets what both sides must support: the engine must be
able to run it, and the requesting system must send what it understands.
