# Transformation without arguments

For a transformation taking no extra arguments, all you have to do is create a class extending [AbstractTransformation](https://github.com/jamesrr39/image-enhancer/blob/master/transformation-platform/src/main/java/net/jr39/image_enhancer/transformation_platform/graphics/transformations/AbstractTransformation.java), and use [GenericTransformationArgs](https://github.com/jamesrr39/image-enhancer/blob/master/transformation-platform/src/main/java/net/jr39/image_enhancer/transformation_platform/graphics/transformations/GenericTransformationArgs.java) as the transformation arguments.

Here's an example of a class for a simple transformation that takes an image and changes the red component of every pixel to 255:

    package my_package;

    import java.awt.Point;
    import java.awt.image.BufferedImage;
    import java.awt.Color;

    public class MaxOutRedTransformation extends AbstractTransformation<GenericTransformationArgs>{

    	public MaxOutRedTransformation(GenericTransformationArgs transformationArgs) {
          super(transformationArgs);
    	}

    	@Override
    	protected int transformPixel(Point point, int colour, BufferedImage image) {
          Color newColour = new Color(colour);
          newColour.setRed(255);
          return newColour.getRGB();
    	}

    }
