Marz Guitar Workbench Wiki
==========================

Documentation is work in progress too ;)

Parameters
----------



## Scale
Parameter|Description|Example|Options
---|---|---|---
Bass|Bass Scale|647.7|
Treble|Treble Scale|647.7|

## Nut
Parameter|Description|Example|Options
---|---|---|---
Thickness|Thickness|5|
Spacing|String spacing|Equal Gap|[Equal Center], [Equal Gap]
Position|Position|Parallel to fret zero|[Parallel to fret zero], [Perpendicular to Mid Line]
Offset|Offset|0|
Depth|Depth into the fretboard|5|
StringDistanceProj|Distant from first to last String at average nut position|34.5|

## Neck
Parameter|Description|Example|Options
---|---|---|---
Joint|Joint Type|Set In|[Bolt On], [Set In], [Through All]
StartThickness|Thickness at nut position|15|
EndThickness|Thickness at heel transition start position|15|
JointFret|Number of fret where heel transition starts|16|
TopOffset|Offset beteen body top and fretboard bottom|2|
Angle|Break angle|0|
TenonThickness|Tenon Thickness if Set In Neck|0|
TenonLength|Tenon Length if Set In Neck|0|
TenonOffset|Tenon Offset if Set In Neck|0|
Profile|Neck profile|C Classic|C Classic, D Classic, V Classic, More by configuration...
TransitionLength|Length of the heel transition|50|
TransitionTension|Tension of the heel transition|35|
TransitionFunction|Math function of the heel transition|Catenary|[Catenary], [Quadratic], [Quadratic-Catenary], [Catenary-Quadratic]

## Fretboard
Parameter|Description|Example|Options
---|---|---|---
Thickness|Board thickness|7|
StartRadius|Radius at nut|254.0|
EndRadius|Radius at end|355.6|
StartMargin|Margin before nut|5|
EndMargin|Margion after last fret|5|
SideMargin|Side margin|3|
FretNipping|Nipping distance|2|
PerpendicularFret|Number of perpendicular fret|7|
Frets|Number of frets|24|

## Bridge
Parameter|Description|Example|Options
---|---|---|---
BassCompensation|Compensation on bass scale|0|
TrebleCompensation|Compensation on treble scale|0|
StringDistanceProj|String Distance at Bridge (Projected to vertical)|63|
Height|Height of the bridge from body's top to strings|16.363|

## HeadStock
Parameter|Description|Example|Options
---|---|---|---
Width|Max width|80|
Length|Max length|220|
Thickness|Thickness|15|
Depth|Max width|5|
TransitionLength|Max width|20|
TransitionTension|Max width|12|
VoluteStart|Volute Start distance|30|
Angle|Break Angle|9|

## TrussRod
Parameter|Description|Example|Options
---|---|---|---
Length|Total Length of trussRod|430|
Width|Channel width|6|
Depth|Channel depth|9|
HeadLength|Head length|20|
HeadWidth|Head width|8|
HeadDepth|Head depth|11|
TailLength|Tail length|0|
TailWidth|Tail width|0|
TailDepth|Tail depth|0|
End|Distance from neck start (nut)|0|

## StringSet
Parameter|Description|Example|Options
---|---|---|---
Gauges|Gauges of the strings in INCHES|['0.010', '0.013', '0.017', '0.026', '0.036', '0.046']|

## FretWire
Parameter|Description|Example|Options
---|---|---|---
TangDepth|Fret slot depth|1.397|
TangWidth|Fret slot width|0.508|
CrownHeight|Crown Height|0.9906|
CrownWidth|Crown Width|2.1336|

## Body
Parameter|Description|Example|Options
---|---|---|---
TopThickness|Thickness of Top|5|
BackThickness|Thickness of Back|40|
Length|Max Length of Body Blank|550|
Width|Max Width of Body Blank|350|
NeckPocketDepth|Depth of Neck Pocket|20|
NeckPocketLength|Length of Neck Pocket|55|
