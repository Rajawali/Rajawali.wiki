AWD parsing is an active development feature for the Rajawali engine to normalize models and to permit use of more tools for export like 3DS Max. The Max exporter for Away 3D has a large community supporting it and the export options are extremely simple reducing the learning curve for artists and developers new to Rajawali. To learn more about the AWD format, please read the [latest AWD specification](https://github.com/awaytools/awd-sdk/tree/master/docs).

To test the latest AWD implementation, please use the following branch.
https://github.com/MasDennis/Rajawali/tree/AWD-Continuation

## Parser Status
Currently the parser is functional for many common needs. It supports multiple objects and multiple simple materials (one per object, multiple per object may or may not work). The simple material support is diffuse only with or without texturing. Additional material support will come when the changes to the Anchor Steam materials is finalized. Animations are the last 'major' feature left to support. Support is coming just not quite yet. Right now the AWD parser is a 100% replacement for most mobile friendly OBJ models as well as several other basic model types. MD2 and MD5 models converted to AWD should also work depending on the material configuration.

Along side animations, lighting and scene support are planned for support. Currently scenes are not yet finalized in the AWD standard and we will have to wait until that is in place before supporting it. Lighting will likely make it in to the engine at least partially before scenes and animations as basic lights should be simple to support.

## Convert Models to AWD Using Away Builder
The Away3D team has built an excellent tool for converting many common formats to AWD format. Many of their are more robust than the ones provided in Rajawali allowing you an easy way to convert models to a Rajawali friendly format. You can download the latest [Away Builder source](https://github.com/awaytools/AwayBuilder) or get [Away Builder](http://away3d.com/awaybuilder/) in an installer form from their site.

## Exporting From Max
Get the Max plugin here: [AWD Max Plugin](https://code.google.com/p/awd/downloads/list)

After installing the max plugin, you can now export existing models as part of the normal export menu in File > Export. When exporting be sure to set the compression type to 'NONE' as DEFLATE and LZMA are unsupported. Other options in the exporter may or may not affect the ability to parse a model. If you find specific configurations that fail, please let us know.

## Rendering The Model
AWD parsing is identical to the use of other parsing formats in Rajawali. You only need to instantiate the parser with an instance of the renderer and provide the resource or file path to the model. As with other parsers, you then only need to call the parse method and be sure to handle exceptions.

**From a resource**
```java
	AWDParser parser = new AWDParser(getContext().getResources(), mTextureManager,
		R.raw.somemodel);
	parser.parse();
	BaseObject3D obj = parser.getParsedObject();
	// Configure the object as needed
	addChild(obj);
```

**From a file**
```java
	AWDParser parser = new AWDParser(this, new File(
		Environment.getExternalStorageDirectory(), "somemodel.awd"));
	parser.parse();
	BaseObject3D obj = parser.getParsedObject();
	// Configure the object as needed
	addChild(obj);
```

## Add Custom Features
AWD file format supports up to 65k custom blocks. Block parsing is explained in the specification and is supported by the Rajawali AWD parser. To add a custom block parser you must extend ABlockParser and then register the class with the parser using the correct namespace and block id.

```java
public class CustomAWDParser extends AWDParser {
   // constructors and such..

   // Register custom block parser
   @Override
   protected void onRegisterBlockClasses(SparseArray<Class<? extends ABlockParser>> blockParserClassesMap) {
      // Get the class ID for the block parser with a namespace of 15 and a block id of 1
      final int classID = getClassID(15, 1);

      // Add the class to the list of known block parsers.
      blockParserClassesMap.put(classID, CustomBlockParser.class);
   }
}
```