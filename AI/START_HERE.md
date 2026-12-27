# NewBeggining - public workspace test

Scope: this UE 4.27 repository only. Not the new UE 5.6 project.
Snapshot reviewed: `e13b4a0`. No build or editor tests performed.

## Entry points
- [Project descriptor](../NewBeggining.uproject) - runtime module `NewBeggining`.
- [Module dependencies](../Source/NewBeggining/NewBeggining.Build.cs).
- [Camera pawn](../Source/NewBeggining/StrategicCamera.cpp) and [input mappings](../Config/DefaultInput.ini).
- [Vessel declarations](../Source/NewBeggining/BaseVessel.h) and [implementation](../Source/NewBeggining/BaseVessel.cpp).

## What the source confirms
- The camera spring arm starts at 1500 units. The C++ input setup calls only its parent.
- `ABaseVessel::TakeDamage(int32)` has an empty C++ body at this revision.
- Blueprint assets exist; their graphs and runtime behavior have not been verified.

## Handoff rule
Keep public notes limited to public code. Record the reviewed revision, confirmed behavior,
open questions and manual test results separately. Do not infer gameplay from filenames.
