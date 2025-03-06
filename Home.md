# ShapeBench user manual

![](https://raw.githubusercontent.com/bartvbl/Shapebench/refs/heads/main/misc/wiki-images/correspondences.svg)

## Aim

This benchmark is intended to evaluate algorithms that discover point to point correspondences between 3D surfaces through the use of local 3D shape descriptors. A local 3D shape descriptor is a representation of all 3D surfaces contained within a volume surrounding a point. These surfaces are usually represented by the descriptor in the form of an array of numbers. Descriptors can be compared much faster than 3D surfaces, and have the potential to be indexed for faster retrieval. 

Many algorithms producing these representations of 3D surfaces have been proposed to date (we'll refer to them as _methods_). To be practically applicable, a method must be able to correctly identify matching surfaces under a wide variety of conditions. These include:
* Clutter: additional objects being present within the vicinity of an object of interest
* Occlusion: portions of shapes being missing
* Noise in the surfaces being compared induced by the method by which those surfaces were captured

This benchmark aims to measure the impact of each of these phenomena on the matching performance of a given method. Real-world captures of 3D data inherently contain a combination of the conditions listed above. The benchmark therefore simulates the effect of these conditions on CAD-like objects, which allows assessing the impact of each phenomenon in isolation. 

## Benchmark Architecture

This is done by applying a sequence of one or more "filters", which each apply a fixed-function modification on the input object, and measuring the extent to which a method is able to determine .

The benchmark is extensible in two ways:
- Methods
- Filters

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