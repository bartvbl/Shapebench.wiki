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

#### Step 1: Create a method class



`namespace ShapeBench {
    struct MethodName : public ShapeBench::Method<DescriptorType> {
        static void init(const nlohmann::json& config) { }

        __host__ __device__ static __inline__ float computeDescriptorDistance(
                const DescriptorType& descriptor,
                const DescriptorType& otherDescriptor,
                float earlyExitThreshold) { }

        static bool usesMeshInput() {
            return false;
        }

        static bool usesPointCloudInput() {
            return false;
        }

        static bool hasGPUKernels() {
            return false;
        }

        static bool shouldUseGPUKernel() {
            return false;
        }

        static ShapeDescriptor::gpu::array<DescriptorType> computeDescriptors(
                const ShapeDescriptor::gpu::Mesh& mesh,
                const ShapeDescriptor::gpu::array<ShapeDescriptor::OrientedPoint>& device_descriptorOrigins,
                const nlohmann::json& config,
                const std::vector<float>& supportRadii,
                uint64_t randomSeed) {
            Method<DescriptorType>::throwIncompatibleException();
            return {};
        }
        static ShapeDescriptor::gpu::array<DescriptorType> computeDescriptors(
                const ShapeDescriptor::gpu::PointCloud& cloud,
                const ShapeDescriptor::gpu::array<ShapeDescriptor::OrientedPoint>& device_descriptorOrigins,
                const nlohmann::json& config,
                const std::vector<float>& supportRadii,
                uint64_t randomSeed) {
            Method<DescriptorType>::throwIncompatibleException();
            return {};
        }

        static ShapeDescriptor::cpu::array<DescriptorType> computeDescriptors(
                const ShapeDescriptor::cpu::Mesh& mesh,
                const ShapeDescriptor::cpu::array<ShapeDescriptor::OrientedPoint>& descriptorOrigins,
                const nlohmann::json& config,
                const std::vector<float>& supportRadii,
                uint64_t randomSeed) {
            Method<DescriptorType>::throwIncompatibleException();
            return {};
        }

        static ShapeDescriptor::cpu::array<DescriptorType> computeDescriptors(
                const ShapeDescriptor::cpu::PointCloud& cloud,
                const ShapeDescriptor::cpu::array<ShapeDescriptor::OrientedPoint>& descriptorOrigins,
                const nlohmann::json& config,
                const std::vector<float>& supportRadii,
                uint64_t randomSeed) {
            Method<DescriptorType>::throwIncompatibleException();
            return {};
        }

        static ShapeBench::IntersectingAreaEstimationStrategy getIntersectingAreaEstimationStrategy() {
            return ShapeBench::IntersectingAreaEstimationStrategy::FAST_SPHERICAL;
        }

        static bool isPointInSupportVolume(float supportRadius, ShapeDescriptor::OrientedPoint descriptorOrigin, ShapeDescriptor::cpu::float3 samplePoint) {
            return false;
        }

        static std::string getName() {
            return "METHODNAMEGOESHERE";
        }

        static nlohmann::json getMetadata() {
            nlohmann::json metadata;
            metadata["METHODConfigurationValue"] = 10;
            return metadata;
        }
    };
}`

### Python method

(TODO)