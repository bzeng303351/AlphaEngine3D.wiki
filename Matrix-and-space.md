I will write the matrix operations. 
* Translation. This can be done with 4X4 matrix.
* Rotation about X, Y, Z axis.
* Rotation about any axis and any point in space: R = T * RX * RY * RZ * RY' * RX' * T'
* Dot product of vector.
* Cross product of vector.

There are other useful functions utilized by matrix operations:
1. Judge if a point P is inside a triangle ABC. 
* Suppose P and ABC are in the same plane. If P is inside ABC, AB X AP, BC X BP, CA X CP should have the same sign.
* If P is on the edge of ABC, this method doesn't work.
2. Judge if a point is above or below a plane.
* Use the formula of a plane: f(x, y, z) = a*x + b*y + c*z + d = 0. 
* Calculate f(x, y, z) with the coords of P. The sign of f represents the point is above or below the plane.
3. A plane that goes through the origin point can be calculated by two vectors in the plane. It is the determinant of the matrix made by (x, y, z), (ux, uy, uz), (vx, vy, vz).
4. Judge if a beam is inside an apex.
* I will only use apex made by 3 vectors. 
* Each two vector can form a plane. There will be 3 planes. Note, the sequence of vectors matters.
* The beam is also a point, we can judge which side it is respected to the plane.
* If the point is on the same side of the 3 planes, then the beam is inside the apex.