There are a few ways to render 3D objects on a 2D plane: rasterization, ray casting and ray tracing.

I will use ray casting to get a balance between display quality and speed.

Rasterization takes the vertices of a line or triangle, projects them to the pixels of 2D plane, then draw the rasterized line or triangle, using rasterization algorithms, like Bresenham. Culling  is needed to determine which planes faces the observer, thus needs to be rendered. Clipping is needed when an object intersects the field of view, it determines which part can be seen. The rasterization algorithm is very fast, because it only uses integer addition and subtraction.