* We can use integer to represent the coordinates. In java, integer has 32 bits, that is ~2^9. In real world, the finest dimension is ~0.01 mm or 10^-5 m. An object is on the order of 10 m. A large space can be on the order of 100 m. The range is 10^7. So an integer type is enough to cover the range. We can set the range to be from 10^-5 m to 10^4 m, or from 0.01 mm to 10 km.
* Pros: integer takes less memory, half of double. integer calculation is faster than double. integer is rasterized, if a dot is very close to a line, we can say it is on a line. But with double, the algorithm may tell us it is not on the line.
* Cons: integer might have precision problems with division and square root calculation. Also, with multiplication, the result could be too large and cause overflow problem.

Design parameters:

Atomic size: 0.1 mm

Max range: +- 2 m, so there won't be overflow problem in multiplication.

Grid size: adjustable, multiple of atomic size. This is used to build the objects in the world.

Screen size: use real size, don't normalize to 1.0.

Screen resolution: 0.1 mm, same as atomic size. This is also close to the real pixel size.