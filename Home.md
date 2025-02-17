# ShapeBench user manual

## Construction

The benchmark consists of X major components:
- Methods to be tested
- Filters that each modify the input object
- 

## How to test your method

So you have thought of some cool way to create a new 

Here's what you will need for adding a method to this benchmark:
- A CPU or GPU implementation of your method, which takes a point and a 3D surface (triangle mesh or point cloud) as input, and produces a descriptor representing the 3D surfaces around that point.
- A distance function for computing the dissimilarity between a pair of descriptors
- A shape of the support volume (the volume of geometry being represented by a single descriptor)
- A name for your method




### C++ method



### Python method

(TODO)