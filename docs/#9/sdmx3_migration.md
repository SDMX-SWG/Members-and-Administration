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

The agency SDMXSWG.EXAMPLES is playing the role of maintenance agency for all domain artefacts. The picture above shows the initial design based on best practises for re-use assuming that cross-domain artefacts are available semantically versioned. For the user stories only the code lists CL_AREA (cross-domain) and CL_STO (domain specific) are looked at. Other code lists behave likewise. In case the model is stored in SDMX 2.1, the wild card references are not available. Semantic version are still possible, but version numbers are fixed. This is largely the approach followed so far for the current MES global DSDs. Note that the MES glibal DSDs started with 2-segment version numbers (which are not compatible with semantic versioning) and moved to the semantic versioning approach for changed artefacts in recent years. Thus, the versioning of the current models is not fully consistent over time. This is ignored for this paper, since we rather look into future design options here.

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

Requirement: a new STO code is needed in the DSD. Expected outcome (version numbers removed from here, since they might differ by approach used):

![Expected outcome MA-1](img/MesDsd_MA-1.svg)

From a business perspective, the new code *K3* needs to be added to the domain code list. This should be visible in the representation of the concept in the concept scheme and consequently be allowed to be reported in a dataset using the MES DSD.

#### Implementation in SDMX 3

When using SDMX 3 with semantic versioning and wildcard referencing as shows in the initial example, the implementation is quite straing forward. In fact, the code list is the only artefact to be updated.

![Expected outcome MA-1](img/MesDsd_MA-1_3.svg)

The new code is added, which leads to a new version number of the code list from 1.0.0 to 1.1.0. Since that is a minor version change and the concept scheme inherits minor version changes on the code list (refernce 1.==0+==.0), the concept scheme does not need to be modified. It will automatically resolve to the new version number 1.1.0. As a consequence, also the DSD remains the same and SDMX 3 datasets using the DSD from now on can use the code *K3* in the STO dimension.

![Workflow MA-1 SDMX 3](img/Workflow_MA-1_3.svg)

Note that for the wildcard references to resolve correctly, the SDMx registry needs to be available at runtime. Offline copies of the DSD might be outdated and caches will need to be refreshed.

### Implementation in SDMX 2.1

In SDMX 2.1 the semantic versions are allowed, but the wildcard references are not. Thus the initial model is actually not using the minor version inheritance. Since global DSDs are always versioned, the exact version numbers need to be provided for reference. The model before the change looks thus as follows:

![Original data model in SDMX 2.1](img/MesDsd_MA-1_2.1_before.svg)

Note that all version numbers are fixed. Thus the workflow isslightly more complex for the maintanance agency, since several artefacts will need to be updated.
In case those artefacts are related to multiple maintenance agencies, there is a dependy chanin tu update artefacts in the right oder until the new code will finally be visible in the DSD. The workflow in that case would be:

![Workflow MA-1 SDMX 2.1](img/Workflow_MA-1_2.1.svg)

Afterwards the model has 3 updated artefacts with new version numbers:

![Original data model in SDMX 2.1](img/MesDsd_MA-1_2.1_after.svg)

### MA-2: make a new cross domain code available in my DSD

xxx

![Expected outcome MA-2](img/MesDsd.svg)

### MA-3: add a new domain code to an existing cross-domain code list

xxx

![Expected outcome MA-3](img/MesDsd.svg)

### DP-1 / DC-1: map new codes to reporting / collection system

xxx

![Expected outcome DP-1 / DC-1](img/MesDsd.svg)

## Recommended implementation approach

*weite something here about how the design is recommended based on analysis of approaches and scenarios above*
