# Guideline for migrating to SDMX 3.x

## Problem statement

- How to move from SDMx 2.1 to SDMx 3.x
- Support SDMx 3.x features with 2.1 reporting
- How to retain compatibility

## Stakeholder diagram

In a typical SDMx reporting framework the following roles exist for organisations:

![Stakeholder diagram](img/StakeholderDiagram.svg)

Organisations can also play multiple roles. For the purpose of the guidelines they are looked at independently from each other.

## Main stakeholder interests

- **SDMx SWG: maximum reuse of cross-domain artefacts by the SDMx users, clean SDMx data models for global artefacts**
- **Ownership Group:** stable domain artefacts that provide the backend for smooth data exchange, clean data model
- **Maintenance Agency:** minimum effort in implementing changes
- **Data Consumer:** quick updates of artefacts for new data requirements (mainly adding new codes to existing code lists)
- **Data Provider:** minimum effort in mapping domain artefacts to reporting systems, minimum impact in case of updates

## Main SDMX 3 features

The main features of SDMx 3 we look into here are:

1. **Semanic versioning:** this is only looked at in conjuction with wildcard referencing. Semantic versioning without wildcard referencing is not useful.
1. **Mutliple measures:** in SDMx 2.1 only a single primary measure was allowed. SDMx 3 introduces multiple measures.
1. **Codelist inheritance:** this feature allows to extend existing code lists by reference. Combined with semantic versioning and wildcard referencing, it also allows to automatically update code lists when the reference changes.

## Use case

SDMx MES OG: can we use some new features of SDMx 3 convenient for maintenance agencies (e.g. semantic versioning with wildcard references) to considerably ease time needed for common changes (e.g. adding a code to a code list) by at the same time not forcing a big bang migration for data exchange (data reporters and receivers not being maintenance agencies).

### Example artefacts

For the purpose of the review, a simplified version of a macro-economic DSD is used.

![Smplified MES DSD](img/MesDsd.svg)

The agency SDMXSWG.EXAMPLES is playing the role of maintenance agency for all domain artefacts. The picture above shows the initial design based on best practises for re-use assuming that cross-domain artefacts are available semantically versioned. For the user stories only the code lists CL_AREA (cross-domain) and CL_STO (domain specific) are looked at. Other code lists behave likewise.

### User stories

- As a maintenance agency, I need to…

MA-1: …add a code to a domain code list (e.g. new code in CL_STO)

MA-2: …make a new cross-domain code available in my domain DSD (e.g. a new code in CL_AREA added in the cross domain concept)

MA-3: …add a new domain code to an existing cross-domain code list (e.g. a custom code added to CL_AREA)

- As a data provider, I need to…

DP-1: map any of the changes done by the MA-\* user stories to my database

- As a data consumer, I need to…

DC-1 == DP-1 on the receiving side

## Approaches and Scenarios

For each of the user stories we look at three potantial implementaton scenarios:

- Pure SDMX 2.1 (current approach)
- Pure SDMX 3 (future approach)
- Hybrid SDMX 3 for design and SDMX 2.1 for data exchange (recommended approach during transistion period)

The hybrid approach is defined as a target approach, since it is not realistic that globally organisations would move rom SDMx 2.1 to SDMX 3 in a big bang approach, not even for an important global domain like macro-economic statistics. It needs to be specified which SDMX 3 features are useable for such an approach, which are not useable, and how the design needs to cater for it.

### MA-1: add a new code to a domain code list

xxx

### MA-2: make a new cross domain code available in my DSD

xxx

### MA-3: add a new domain code to an existing cross-domain code list

xxx

### DP-1 / DC-1: map new codes to reporting / collection system

xxx

## Recommended implementation approach

*weite something here about how the design is recommended based on analysis of approaches and scenarios above*
