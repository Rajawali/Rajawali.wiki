### Some Background
Rajawali has recently gained a powerful new tool: `RajawaliScene`. 

`RajawaliScene` handles managing all the contents of a 3D scene, but relies on `RajawaliRenderer` to manage the OpenGL context. This means that `RajawaliRenderer` no longer has a list of `BaseObject3D` children which you populate. This has opened the door to all sorts of post processing effects and high level of detail lighting. To ease the transition, and for those people who want to create simple scenes, some default behavior has been added so that things happen _automagically_. 

`RajawaliRenderer`'s constructor will automatically instantiate and select a `RajawaliScene` and `RajawaliScene` will automatically instantiate and select a `Camera`. The former API in `RajawaliRenderer` related to adding items to the scene has been retained, though redirected to the currently displayed scene. 

 `RajawaliScene` itself completely thread safe and allows for adding, removing, switching and replacing of `Animation3D` animations, `BaseObject3D` children, `Camera` objects, `IPluginRenderer` objects at anytime. Similarly, `RajawaliRenderer` has been made thread safe and allows for the adding, removing, switching and replacing of scenes at any time. Please note that while these classes are thread safe, the objects within them are not. Unfortunately, this required a few breaking changes which you will need to adjust for:

- You can no longer access the camera directly. If you want the camera being used to render the scene, call `RajawaliRenderer.getCurrentCamera()`. A note of caution though, this returns the currently used camera in the currently used scene. If you save this reference and then switch scenes or cameras, you will get unexpected results.
- You can no longer access the list of children directly. If you need a list of the children for whatever reason, you can retrieve a shallow copy (different list, same contents) which will allow you to manipulate the children. Please remember that the children are not thread safe currently so careless manipulation may cause unexpected behavior. 
- You can no longer directly access the `TextureManager` of `RajawaliRenderer`. You can however get a reference to it. In the future, texture additions will be only possible by queuing them to `RajawaliRenderer`. 
- Post processing filters no longer work. A fix is in development for this and will allow for much more sophisticated effects. Please see [Issue #648](https://github.com/MasDennis/Rajawali/issues/648) for more information.

### The Details

First, lets look at how to update old scenes to work with the new library. Below is the `initScene()` method from RajawaliExamples Basic Example (#1):

```java
protected void initScene() {
		mLight = new DirectionalLight(1f, 0.2f, -1.0f); // set the direction
		mLight.setColor(1.0f, 1.0f, 1.0f);
		mLight.setPower(2);

		Bitmap bg = BitmapFactory.decodeResource(mContext.getResources(), R.drawable.earthtruecolor_nasa_big);
		DiffuseMaterial material = new DiffuseMaterial();
		mSphere = new Sphere(1, 18, 18);
		mSphere.setMaterial(material);
		mSphere.addLight(mLight);
		mSphere.addTexture(mTextureManager.addTexture(bg));
		addChild(mSphere);

		getCurrentCamera().setZ(4.2f); //<--This was the only change required!
	}
```