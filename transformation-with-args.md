# Transformation with arguments

If your argument requires arguments, create a class extending [GenericTransformationArgs](https://github.com/jamesrr39/image-enhancer/blob/master/transformation-platform/src/main/java/net/jr39/image_enhancer/transformation_platform/graphics/transformations/GenericTransformationArgs.java)

Then, [create your transformation class](./simple-transformation.md), replacing `GenericTransformationArgs` with the class you just created.

See [BrightenTransformation](https://github.com/jamesrr39/image-enhancer/blob/master/transformation-platform/src/main/java/net/jr39/image_enhancer/transformation_platform/graphics/transformations/BrightenTransformation.java) for an example.
