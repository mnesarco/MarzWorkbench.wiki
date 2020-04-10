Marz Guitar Workbench Wiki
==========================

Documentation is work in progress too ;)

Parameters
----------

## Scale
Parameter|Description|Example|Options
---|---|---|---
Scale_Bass|Bass Scale|647.7|
Scale_Treble|Treble Scale|647.7|

## Nut
Parameter|Description|Example|Options
---|---|---|---
Nut_Thickness|Thickness|5|
Nut_Spacing|String spacing|NutSpacing.EQ_GAP|EQ_CENTER, EQ_GAP
Nut_Position|Position|NutPosition.PARALLEL|PARALLEL, PERPENDICULAR
Nut_Offset|Offset|0|
Nut_Depth|Depth into the fretboard|5|
Nut_StringDistanceProj|Distant from first to last String at average nut position|34.5|

## Neck
Parameter|Description|Example|Options
---|---|---|---
Neck_Joint|Joint Type|NeckJoint.SETIN|BOLTED, SETIN, THROUHG
Neck_StartThickness|Thickness at nut position|15|
Neck_EndThickness|Thickness at heel transition start position|15|
Neck_JointFret|Number of fret where heel transition starts|16|
Neck_TopOffset|Offset beteen body top and fretboard bottom|2|
Neck_Angle|Break angle|0|
Neck_TenonThickness|Tenon Thickness if Set In Neck|0|
Neck_TenonLength|Tenon Length if Set In Neck|0|
Neck_TenonOffset|Tenon Offset if Set In Neck|0|
Neck_Profile|Neck profile|C Classic|C Classic, D Classic, V Classic, More by configuration...
Neck_TransitionLength|Length of the heel transition|50|
Neck_TransitionTension|Tension of the heel transition|35|
Neck_TransitionFunction|Math function of the heel transition|TransitionFunction.CATENARY|CATENARY, QUADRATIC, QUADRATIC_CATENARY, CATENARY_QUADRATIC

## Fretboard
Parameter|Description|Example|Options
---|---|---|---
Fretboard_Thickness|Board thickness|7|
Fretboard_StartRadius|Radius at nut|254.0|
Fretboard_EndRadius|Radius at end|355.6|
Fretboard_StartMargin|Margin before nut|5|
Fretboard_EndMargin|Margion after last fret|5|
Fretboard_SideMargin|Side margin|3|
Fretboard_FretNipping|Nipping distance|2|
Fretboard_PerpendicularFret|Number of perpendicular fret|7|
Fretboard_Frets|Number of frets|24|

## Bridge
Parameter|Description|Example|Options
---|---|---|---
Bridge_BassCompensation|Compensation on bass scale|0|
Bridge_TrebleCompensation|Compensation on treble scale|0|
Bridge_StringDistanceProj|String Distance at Bridge (Projected to vertical)|63|
Bridge_Height|Height of the bridge from body's top to strings|16.363|

## HeadStock
Parameter|Description|Example|Options
---|---|---|---
HeadStock_Width|Max width|80|
HeadStock_Length|Max length|220|
HeadStock_Thickness|Thickness|15|
HeadStock_Depth|Max width|5|
HeadStock_TransitionLength|Max width|20|
HeadStock_TransitionTension|Max width|12|
HeadStock_VoluteStart|Volute Start distance|30|
HeadStock_Angle|Break Angle|9|

## TrussRod
Parameter|Description|Example|Options
---|---|---|---
TrussRod_Length|Total Length of trussRod|430|
TrussRod_Width|Channel width|6|
TrussRod_Depth|Channel depth|9|
TrussRod_HeadLength|Head length|20|
TrussRod_HeadWidth|Head width|8|
TrussRod_HeadDepth|Head depth|11|
TrussRod_TailLength|Tail length|0|
TrussRod_TailWidth|Tail width|0|
TrussRod_TailDepth|Tail depth|0|
TrussRod_End|Distance from neck start (nut)|0|

## StringSet
Parameter|Description|Example|Options
---|---|---|---
StringSet_Gauges|Gauges of the strings in INCHES|['0.010', '0.013', '0.017', '0.026', '0.036', '0.046']|

## FretWire
Parameter|Description|Example|Options
---|---|---|---
FretWire_TangDepth|Fret slot depth|1.397|
FretWire_TangWidth|Fret slot width|0.508|
FretWire_CrownHeight|Crown Height|0.9906|
FretWire_CrownWidth|Crown Width|2.1336|

## Body
Parameter|Description|Example|Options
---|---|---|---
Body_TopThickness|Thickness of Top|5|
Body_BackThickness|Thickness of Back|40|
Body_Length|Max Length of Body Blank|550|
Body_Width|Max Width of Body Blank|350|
Body_NeckPocketDepth|Depth of Neck Pocket|20|
Body_NeckPocketLength|Length of Neck Pocket|55|