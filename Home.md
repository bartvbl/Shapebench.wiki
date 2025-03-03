# ShapeBench user manual

## Aim

This benchmark is intended to evaluate algorithms that discover point to point correspondences between 3D surfaces through the use of local 3D shape descriptors. A local 3D shape descriptor is a representation of all 3D surfaces contained within a volume surrounding a point. These surfaces are usually represented by the descriptor in the form of an array of numbers. Descriptors can be compared much faster than 3D surfaces, and have the potential to be indexed for faster retrieval. 

Many algorithms producing these representations of 3D surfaces have been proposed to date (we'll refer to them as `methods`). Methods must Since methods represent geometric information of any resolution into what is usually a fixed-sized array, the operation performed by a method is inherently lossy. Meanwhile, practical applications of 3D recognition methods must contend with all complexities caused by real-world phenomena. This includes amongst others various kinds of noise induced by the means by which a 3D shape has been captured, portions of shapes being missing (occlusion), or additional objects being present within the vicinity of an object of interest (clutter). 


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

All methods are found in the src/methods directory in this repository. To create a new method, [make a copy of the template file](https://github.com/bartvbl/Shapebench/blob/main/src/methods/__methodTemplate.h) and place it in the same directory. There are step-by-step instructions inside this file. You can also refer to the other methods in the directory to see how they do things.

### Python method

(TODO)