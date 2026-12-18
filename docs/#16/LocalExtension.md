# Local extensions of shared DSDs

## Governance scenarios

A shared DSD could be a global DSD or a DSD shared by multiple organisations. There are two potential scenarios for creating a local variant of a shared DSD:

1. **Autonomous governance:** Local maintenance agencies independently decide to extend an existing DSD, without prior involvement or coordination with the central maintenance agency.
1. **Distributed governance:** The central maintenance agency anticipates local extensions and knows which maintenance agencies will be responsible for them.
1. **Hybrid governance:** The central maintenance agency is not aware of the local extensions (like in the autonomous governance case). However, local agencies coordinate among each other to minimise maintenance effort in the group.

## Example use case

To describe the scenarios, a simplified version of the sustainable development goals (SDG) DSD will be used. It will be shown under the maintenance agency SDMXSWG.EXAMPLES. The real SDG DSD is much more complex. It is available on the SDMX Global Registry here: <https://registry.sdmx.org/sdmx/v2/structure/datastructure/IAEG-SDGs/SDG/+>

In our simplified version we just have the dimensions *FREQ, REF_AREA*, *SERIES*, *TIME_PERIOD* and a single primary measure- The series code list contains 3 series codes that are in the global DSD.

![Simplified SDG DSD](img/SDG.svg)

We further assume that SDMx 3, semantic versioning, and wildcard references to minor updates is used for the DSD design.

In our use case, local agencies would like to extend the SERIES code list to add national series to the global code list. Let us call those local agencies ALICE, BOB, and CHARLIE.

## Autonomous governance

This scenario assumes that the central maintenance agency (*SDMXSWG.EXAMPLES*) does not know that ALICE, BOB, or CHARLIE want to extend the SDG DSD and they have no agreement with those agencies. The DSD is created as pictured above. For a local extension, each of the agencies ALICE, BOB, and CHARLIE have to create their own DSD. They can reference the original concepts from the original concept schemes, but will need to create a local representation of the code list for the *SERIES* concept. Assuming that ALICE, BOB, and CHARLIE work completely independent of each other, each agency will have their own DSD.

![Autonomous governance result](img/AutGov.svg)

The picture above only shows ALICE. BOB and CHARLIE would work likewise, leading to 4 DSDs and 4 code lists in total. If ALICE, BOB, and CHARLIE use code list inheritence, they would still import minor and patch changes done by the central maintenance agency into their DSD automatically without needing to version their artefacts.

The main advantage of that approach is that all agencies can operate independently of each other while still ensuring some re-use (concept schemes, concepts, all code list except the ones extended).

The main drawback of that approach is that DSDs are maintained separately and merging datasets from different data providers does not work seamless.

## Distributed governance

This scenario assumes that that the central maintenance agency (*SDMXSWG.EXAMPLES*) knows upfront which other agencies will extend the DSD. They have an agreement with ALICE, BOB, and CHARLIE.

They create the code list CL_SERIES initially inherting empty code lists maintained by ALICE, BOB, and CHARLIE.

![Distributed governance result](img/DistGov.svg)

In the example picture above, ALICE has already added local codes, while BOB and CHARLIE did not yet do that. The green box plus the yellow marked ones show the compiled content of the code list.

Since the central maintenance agency used wildcard references to a minor change, local extensions are automatically available in the global DSD. Standard code list inheritance features such as prefixing are available in case local extensions need to be protected (e.g. ALICE gets prefix A_, BOB gets prefix B_, and CHARLIE gets prefix C_). Otherwise the governance agreement would need to include rules how the code list may be extended by the local agencies to avoid conflicts.

The main advantage is that there is only a single global DSD that works with all local extensions and data sharing work seamless. Local agencies will only need to maintain their extensions and do not need to create extra DSDs. Only in case of major changes (e.g. a local code is removed), the central maintenance agency will need to create a new central DSD version.

## Hybrid scenario

Hybrid scenarios are possible. For instance ALICE, BOB, and CHARLIE might agree to cooperate on the local extensions. ALICE agrees to be the coordinator of the group and creates a DSD in the same way the central maintenance agency would create the DSD by referencing their own extension plus the code lists maintained by BOB and CHARLIE.

![Hybrid governance result](img/Hybrid.svg)

In this case there would be 2 DSDs, a central one and one issued by ALICE that also supports local extensions done by BOB and CHARLIE.  The green box plus the yellow marked ones show the compiled content of the code list in the DSD issued by ALICE. The DSD issued by the central maitenance agency will still only be aware of the green box and not of the yellow ones.

Hybrid governance is more effort than the distributed scenario and less effort than the autonomous scenario.

## Comparison of scenarios

The table below compares the three scenarios with numbers based on the example artefacts described above.

| Scenario | DSDs | New local code added | Local code removed | New agency DAVE comes in | Best for |
|----|----|----|----|----|----|
| Autonomous governance | 4 | only local DSD is aware | New major version of local DSD and code list,<br>central and other local DSDs are not aware | DAVE creates their DSD and code list<br>Others are not aware | No formal relationship between agencies<br>No need for data integration |
| Distributed governance | 1 | central DSD is aware | central DSD is not aware, <br>new major version needed by central maintenance agency | Central agency creates new minor code list inheriting also from DAVE:CL_SERIES(1.0+.0). Central DSD is now also aware of DAVE codes. Minor change works, since only codes are added. | Formal relationship between agencies<br>Need for global data integration |
| Hybrid goverance | 2 | central DSD is not aware,<br>local DSD is aware | central DSD is not aware,<br>new major version of local DSD needed | DAVE agrees with ALICE, otherwise same as distributed governance. | Formal relationship between local agencies but not with central agency<br>Need for local data integration |
