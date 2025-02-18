# ShapeBench user manual

## Aim

This benchmark is intended to evaluate algorithms that discover point to point correspondences between 3D surfaces through the use of local 3D shape descriptors. A local 3D shape descriptor is a representation of all 3D surfaces surrounding a point, usually in the form of an array of numbers. Descriptors can be compared much faster than 3D surfaces, and have the potential to be indexed for faster retrieval. 

The benchmark subjects descriptor methods to 

## Construction

The benchmark consists of X major components:
- Methods to be tested
- Filters that each modify the input object
- 

## How to test your method

So you have thought of some cool way to create a new method for 3D surface matching. 

Here's what you will need for adding a method to this benchmark:
- A CPU or GPU implementation of your method, which takes a point and a 3D surface (triangle mesh or point cloud) as input, and produces a descriptor representing the 3D surfaces around that point.
- A distance function for computing the dissimilarity between a pair of descriptors
- A shape of the support volume (the volume of geometry being represented by a single descriptor)
- A name for your method




### C++ method



### Python method

(TODO)