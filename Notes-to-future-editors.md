This section has nothing to do with how to run this version of Slic3r however is more about information about the project. If you've clicked on this thinking it will help you run it, you're in the wrong place. If you want to implement more changes or are curious on how these patterns were made, this is the right place.
#Patterns
## Hexagon Pattern
This is a brief talk-through of how the hexagon pattern works.
- A bounding box of the exterior polygon is made (the polygon outline for that layer). It is rotated to the desired infill angle so as the pattern can be generated horizontally
- The infill generation starts with a single "cell" of the pattern. It then tessellates this pattern vertically by moving the centre and re-adding the points until it reached This cell is then generated vertically across the bounding box. 
- The first set of points is reversed and the x increments by the pattern width and an inverted version of the pattern is made. The points are reversed to optimise the printing paths.
- The points are then added as a single polygon to the list of polygons. 
- The base x is the moved across and this is repeated until the entire bounding box is filled.
- The polygons are then clipped with the exterior polygon layer and rotated back.

## Custom
The custom path only differs in the way that polylines are used instead of polygons as not all of the paths are closed.

# Adding/ Removing pattern
This commit adding the arrowhead pattern shows all the relevant changes that need to be made in order add a new infill pattern: https://github.com/PerJoeAdAstra/Slic3r_Metamaterials/commit/a67c3f9f3fb8db0401fe58d6e91bfcb028bfd7e7