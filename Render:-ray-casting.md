There are a few ways to render 3D objects on a 2D plane: rasterization, ray casting and ray tracing.

I will use ray casting to get a balance between display quality and speed.

Rasterization takes the vertices of a line or triangle, projects them to the pixels of 2D plane, then draw the rasterized line or triangle, using rasterization algorithms, like Bresenham. Culling  is needed to determine which planes faces the observer, thus needs to be rendered. Clipping is needed when an object intersects the field of view, it determines which part can be seen. The rasterization algorithm is very fast, because it only uses integer addition and subtraction.

Ray casting is like the observer is shooting lots of rays in the field of view, covering different angles. Each ray represents a pixel on the 2D plane. It returns the color of whichever object the ray bumps into. This method is slower than rasterization, but gives a better result. It should not be a problem for computers nowadays, because people have been using it for video games decades ago.

Ray tracing is a step forward from ray casting. It assumes that after the ray hits an object, it is reflected for refracted to other objects, so it will check the ray path over and over again. It requires much more computation than ray casting and is slow. It is only used in film rendering. So I don't use it here.