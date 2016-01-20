High Level Overview
1. Start with just polygons
2. One action is one svg
3. Each mutation would edit the svg by adding, removing, or editing a polygon in the svg
4. Each iteration will make multiple mutations which will be scored based on a Bitmap comparison with the input image
5. Keep svg with highest score
