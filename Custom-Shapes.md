# Custom Shape Import

You can import custom shapes for Body and Headstock from SVG files. Each SVG File must contain at least a **contour** PATH and a **midline** PATH, and optionally any number of pocket paths.

## Note about compatibility

OS          |FC0.19.x      |FC0.20.x      |FC0.21.x  | FC0.22.x 
------------|--------------|--------------|----------|----------
Windows 10  |Not supported |Not supported |**Works** |**Works**            
Linux       |Not supported |Not supported |**Works** |**Works**              
Mac         |Not supported |Not supported |**Works** |**Works**       


## Example svg files

![Specs](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/wiki/custom-svg-headstock-doc.svg)


### Headstock
[Download example file](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example_custom_headstock.svg)

### Body
[Download example file](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example_custom_body.svg)


![Body](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/wiki/custom-svg-body-doc.svg)


## Shapes

ID|Description
---|---
contour|Any path with **id=countour** will be used to cut the custom shape. It must be a closed path.
midline|An open path with **id=midline** that intercepts the contour path at exactly one point. The intersection point will be used to position the shape, it must coincide with the middle of the line where the neck connects with the headstock or the body.
transition|An open path with **id=transition** that intercepts the contour path at exactly two points. This reference will be used to create a transition between the nut and the headstock.
bridge|Any path with **id=bridge** will be used to set the neck in the right position. It must intersect the imaginary midline.

## Holes and Pockets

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
hb3_0_1000| Carve 10mm on body Back only
ht4_0_1000| Carve 10mm on body Top only


## Notes

* The SVG file must be in real scale.
* Headstock path must be oriented horizontally with midline interception at left.
* Body path must be oriented horizontally with midline interception at right.

---

# Fretboard Inlays

Fretboard inlays are positioned a little different than other pockets because they change position based on scales. 
The rules for inlay import are the following:

Any path with id pattern: **f{fretnum}\_** will be carved into the fretboard at **fretnum** position. Note that the last character is an underscore and it is mandatory.

Parameter|Type|Description|Examples
---|---|---|---
fretnum|int|it is the number of the fret where the inlay will be put.|3,5,7,9,12,15,17...

### Examples

ID |Description
---|---
f3_|Inlay for the 3th fret
f5_|Inlay for the 5th fret
f7_|Inlay for the 7th fret

[Download example file](https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example-fret-inlays.svg)

<img src="https://github.com/mnesarco/MarzWorkbench/raw/master/docs/examples/example-fret-inlays.svg" width="480" alt="Custom Inlays"/>
