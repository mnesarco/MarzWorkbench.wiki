# Custom Shape Import

You can import custom shapes for Body and Headstock from SVG files. Each SVG File must contain at least a **contour** PATH and a **midline** PATH, and optionally any number of pocket paths.

## Note about compatibility

OS          |FC0.18.4+  |FC0.19.x
------------|-----------|----------
Windows 10  |**Works**  |N/A
Linux       |Works*     |**Works**
Mac         |Not tested |Not tested

\* In some distributions, there is a compatibility problem between FreeCAD 0.18.x libs and system libs for xml parsing (xml.sax).
FC0.19.x does not have the xml.sax problem.

## Example svg files

![Specs](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/wiki/custom-svg-headstock-doc.svg)


### Headstock
[Download example file](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example_custom_headstock.svg)

### Body
[Download example file](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example_custom_body.svg)


![Body](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/wiki/custom-svg-body-doc.svg)


## Shape

ID|Description
---|---
contour|Any path with id=countour will be used to cut the custom shape. It must be a closed path.
midline|An open path that intercepts the contour path at exactly one point. The intersection point will be used to position the shape, it must coincide with the midle of the line where the neck connects with the headstock or the body.

## Holes and pockets

Any path with id pattern: **h{p}{num}\_{h1}\_{h2}** will be carved into the shape according to h1 and h2 depths:

Parameter|Type|Description|Examples
---|---|---|---
p (optional)|t, b|Mark the hole to be applied through Top(t), Back(b) or both(if omitted). Only applies for Body.
num |int|Any identification number|1
h1 |int|Starting depth of the carve, 0 = top of the solid.|0
h2 |int|Depth of the carve from h1|1000

**h1** and **h2** are specified in **millimeters multiplied by 100**. So 100 means 1mm, 50 means 0.5mm, 1000 means 10mm and so on.

### Examples

ID|Description
---|---
h1_0_1000|Carve from top to 10mm depth
h2_500_1000|Carve 10mm depth starting from 5mm
h3b_0_1000| Carve 10mm on body Back only
h4t_0_1000| Carve 10mm on body Top only


## Notes

* This functionality requires version **0.0.10-alpha or higher.**
* The SVG file must be in real scale.
* Headstock path must be oriented horizontally with midline interception at left.
* Body path must be oriented horizontally with midline interception at right.
