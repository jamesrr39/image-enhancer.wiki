# Writing new transformations for the CLI app

In addition to [writing your new transformation](./writing-transformations.md), if you want to add your transformation to be usable through the CLI app, you'll need to modify the following files:

* `TransformationTypes` - add your transformation into the `TransformationTypes` enum
* `AppArgs`
  * `setTransformationType` - add the string to identify the transformation usage in the CLI (command line interface) app
  * `getTransformationArgs` - add to the switch statement a case that returns `YourTransformationArgs`
  * `getTransformationType` - add to the switch statement a case that returns `YourTransformation`
* `README.md` - please be nice and leave an example set of args for your transformation to be run in the readme!
