Listed here are the details on how the **h**, **l** and **theta** parameters effect the pattern

## Re-entrant hex
**h** corresponds to the height of the outer side of the pattern, **l** corresponds to the width of a side and **theta** is the angle the re-entrant side from the horizontal

![Re-entrant Hexagon](https://github.com/PerJoeAdAstra/Slic3r_Metamaterials/blob/master/images/re-hex.svg)

## Arrowhead
**h** corresponds to the arrow height from bottom point to top point, **l** corresponds to the arrowhead width from leftmost to centre point, **theta** corresponds to the angle downwards from the horizontal of the arrowhead.

![Arrowhead](https://github.com/PerJoeAdAstra/Slic3r_Metamaterials/blob/master/images/arrowhead.svg)

## Re-entrant star
The hexagon patterns are scaled by the fill density. **h** corresponds to the distance from the hexagon point to the outmost star point and **l** corresponds to the distance between the star point and the inside star points.

![Re-entrant Stars](https://github.com/PerJoeAdAstra/Slic3r_Metamaterials/blob/master/images/re-star.svg)

## Custom
Custom is made to be used with the custom python script (Github: https://github.com/PerJoeAdAstra/Metamaterial-custom-infill-tool) which takes a list of points or an SVG converted using Sinhao's SVG to project (Github: https://github.com/Shinao/PathToPoints - Online Converter: https://shinao.github.io/PathToPoints/) and converts it to a txt file formatted to work with this infill. The file **must** be named "infill.txt" and be in the same folder as the modified slic3r executable.

# Other parameters
infill angle - is the angle of the infill direction. This is separate from the fill angle as fill angle effects the rectilinear solid infill layers.