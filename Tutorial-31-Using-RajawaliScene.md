### Some Background
Rajawali has recently gained a powerful new tool: `RajawaliScene`. 

`RajawaliScene` handles managing all the contents of a 3D scene, but relies on `RajawaliRenderer` to manage the OpenGL context. This means that `RajawaliRenderer` no longer has a list of `BaseObject3D` children which you populate. This has opened the door to all sorts of post processing effects and high level of detail lighting. To ease the transition, and for those people who want to create simple scenes, some default behavior has been added so that things happen _automagically_. 

`RajawaliRenderer`'s constructor will automatically instantiate and select a `RajawaliScene` and `RajawaliScene` will automatically instantiate and select a `Camera`. The former API in `RajawaliRenderer` related to adding items to the scene has been retained, though redirected to the currently displayed scene. 

 `RajawaliScene` itself completely thread safe and allows for adding, removing, switching and replacing of `Animation3D` animations, `BaseObject3D` children, `Camera` objects, `IPluginRenderer` objects at anytime. Similarly, `RajawaliRenderer` has been made thread safe and allows for the adding, removing, switching and replacing of scenes at any time. Please note that while these classes are thread safe, the objects within them are not. Unfortunately, this required a few breaking changes which you will need to adjust for:

- You can no longer access the camera directly. If you want the camera being used to render the scene, call `RajawaliRenderer.getCurrentCamera()`. A note of caution though, this returns the currently used camera in the currently used scene. If you save this reference and then switch scenes or cameras, you will get unexpected results.
- You can no longer access the list of children directly. If you need a list of the children for whatever reason, you can retrieve a shallow copy (different list, same contents) which will allow you to manipulate the children. Please remember that the children are not thread safe currently so careless manipulation may cause unexpected behavior. 
- You can no longer directly access the `TextureManager` of `RajawaliRenderer`. You can however get a reference to it. In the future, texture additions will be only possible by queuing them to `RajawaliRenderer`. 
- Post processing filters no longer work. A fix is in development for this and will allow for much more sophisticated effects. Please see [Issue #648](https://github.com/MasDennis/Rajawali/issues/648) for more information.
- FBX parsing does not work.

### The Details

First, lets look at how to update old scenes to work with the new library. Below is the `initScene()` method from RajawaliExamples `RajawaliBasicExampleRenderer`:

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

As you can see, the changes are minimal. The only requirement was to switch from using `mCamera` to `getCurrentCamera()`. In fact, with the exception of the chase camera example, updating all the examples was this simple, so, lets look at the chase camera sample. Below is the `initScene()` method from `RajawaliChaseCamRenderer` in the RajawaliExamples project:

```java
protected void initScene() {
	DirectionalLight light = new DirectionalLight(0, -.6f, .4f);
	light.setPower(1);
		
	// -- create sky sphere
	mSphere = new Sphere(400, 8, 8);
	mSphere.setMaterial(new SimpleMaterial());
		mSphere.addTexture(mTextureManager.addTexture(BitmapFactory.decodeResource(mContext.getResources(), R.drawable.skysphere)));
	mSphere.setDoubleSided(true);
	addChild(mSphere);

	try {
		// -- load gzipped serialized object
		ObjectInputStream ois;
		GZIPInputStream zis = new GZIPInputStream(mContext.getResources().openRawResource(R.raw.raptor));
		ois = new ObjectInputStream(zis);
		mRaptor = new BaseObject3D((SerializedObject3D)ois.readObject());
		mRaptor.setMaterial(new DiffuseMaterial());
		mRaptor.addLight(light);
			mRaptor.addTexture(mTextureManager.addTexture(BitmapFactory.decodeResource(mContext.getResources(), R.drawable.raptor_texture)));
		mRaptor.setScale(.5f);
		addChild(mRaptor);
	} catch(Exception e) {
		e.printStackTrace();
	}	
		
	// -- create a bunch of cubes that will serve as orientation helpers
		
	mCubes = new BaseObject3D[30];
		
	mRootCube = new Cube(1);
	mRootCube.setMaterial(new DiffuseMaterial());
		mRootCube.addTexture(mTextureManager.addTexture(BitmapFactory.decodeResource(mContext.getResources(), R.drawable.camouflage)));
	mRootCube.addLight(light);
	mRootCube.setY(-1f);
	// -- similar objects with the same material, optimize
	mRootCube.setRenderChildrenAsBatch(true);
	addChild(mRootCube);
	mCubes[0] = mRootCube;
		
	for(int i=1; i<mCubes.length; ++i) {
		BaseObject3D cube = mRootCube.clone(true);
		cube.setY(-1f);
		cube.setZ(i * 30);
		mRootCube.addChild(cube);
		mCubes[i] = cube;
	}		
		
	// -- create a chase camera
	//    the first parameter is the camera offset
	//    the second parameter is the interpolation factor
	ChaseCamera chaseCamera = new ChaseCamera(new Number3D(0, 3, 16), .1f);
	// -- tell the camera which object to chase
	chaseCamera.setObjectToChase(mRaptor);
	// -- set the far plane to 1000 so that we actually see the sky sphere
	chaseCamera.setFarPlane(1000);
	replaceAndSwitchCamera(chaseCamera, 0); //<--Also the only change!!!
}
```

So why `replaceAndSwitchCamera()`? If you recall, default behavior has been added to `RajawaliRenderer` and `RajawaliScene`. Namely, the default scene that was created for us also has a default camera of type `Camera`. In this example, we simply don't care about the camera, we are going to replace it with our new camera. Simply replacing it though would leave us without a camera to render with when rendering starts, so we use `replaceAndSwitchCamera()`. This method has two signatures, one which allows you to specify the index to replace, and another allowing you to specify the camera to replace. Here I have used the index, but instead you could call: 
```java 
replaceAndSwitchCamera(getCurrentCamera(), chaseCamera);
```

So that pretty well covers updating...but how do we utilize the new features? This is incredibly powerful and requires some creativity on your part but I have provided a simple example `RajawaliSceneRenderer` in the RajawaliExamples project. For discussion purposes I will include some snippets here, please look at the code for comments explaining it. First, the `initScene()` method:

```java
protected void initScene() {
	mCamera1 = getCurrentCamera(); //We will utilize the initial camera
	mCamera1.setPosition(0, 0, 20);
	mCamera1.setFieldOfView(60);
	mCamera1.setFarPlane(50);
		
	mCamera2 = new Camera(); //Lets create a second camera for the scene.
	mCamera2.setPosition(5, 0, -10);
	mCamera2.setLookAt(0.0f, 0.0f, 0.0f);
	mCamera2.setFarPlane(50);
	mCamera2.setFieldOfView(60);
	mCamera2.updateFrustum(mPMatrix,mVMatrix);
		
	//We are going to use our own scene, not the default
	mScene1 = new RajawaliScene(this, GRAPH_TYPE.OCTREE); 
	mScene1.displaySceneGraph(true);
	//Since we created a new scene, it has a default camera we need to replace
	mScene1.replaceAndSwitchCamera(mCamera1, 0); 
	mScene1.addCamera(mCamera2); //Add our second camera to the scene
		
	//We are creating a second scene
	mScene2 = new RajawaliScene(this, GRAPH_TYPE.OCTREE); 
	mScene2.displaySceneGraph(true);
	//Since we created a new scene, it has a default camera we need to replace
	mScene2.replaceAndSwitchCamera(mCamera1, 0);
	mScene2.addCamera(mCamera2); //Add our second camera to the scene
		
	mLight1 = new DirectionalLight(0, 1, -1);
	mLight2 = new DirectionalLight(0, -1, -1);

	mMaterial = new DiffuseMaterial();
	mMaterial.setUseColor(true);

	mInitialSphere = new Sphere(1, 10, 10);
	mInitialSphere.setScale(0.250f);
	mInitialSphere.setColor(0xFF00BFFF);
	mInitialSphere.setMaterial(mMaterial);
	mInitialSphere.addLight(mLight1);
	mInitialSphere.addLight(mLight2);
	mInitialSphere.setPosition(0, 1, 0);
	mInitialSphere.setRotation(45f, 45f, 45f);
		
	mInitialCube = new Cube(1);
	mInitialCube.setScale(0.250f);
	mInitialCube.setColor(0xFF00BFFF);
	mInitialCube.setMaterial(mMaterial);
	mInitialCube.addLight(mLight1);
	mInitialCube.addLight(mLight2);
	mInitialCube.setPosition(0, 1, 0);
	mInitialCube.setRotation(45f, 45f, 45f);

	mScene1.addChild(mInitialCube); //Add our cube to scene 1
	mScene2.addChild(mInitialSphere); //Add our sphere to scene 2

	//Create a camera animation for camera 1
	mFocal = new Number3D(0, 0, 0);
	mPeriapsis = new Number3D(0, 0, 20);
	mCameraAnim = new EllipticalOrbitAnimation3D(mFocal, mPeriapsis, 0.0,
				OrbitDirection.CLOCKWISE);
	mCameraAnim.setDuration(10000);
	mCameraAnim.setRepeatMode(Animation3D.RepeatMode.INFINITE);
	mCameraAnim.setTransformable3D(mCamera1);
	mCameraAnim.play();
	//Register the animation with BOTH scenes
	mScene1.registerAnimation(mCameraAnim);
	mScene2.registerAnimation(mCameraAnim);
		
	//Replace the default scene with our scene 1 and switch to it
	replaceAndSwitchScene(getCurrentScene(), mScene1);
	//Add scene 2 to the renderer
	addScene(mScene2);
}
```
Great! No we have two scenes, with two cameras each. Now what? Now you can have methods to switch them around:

```java
public void nextCamera() {
	if (getCurrentCamera().equals(mCamera1)) {
		getCurrentScene().switchCamera(mCamera2);
	} else {
		getCurrentScene().switchCamera(mCamera1);
	}
}
	
public void nextScene() {
	if (getCurrentScene().equals(mScene1)) {
		switchScene(mScene2);
	} else {
		switchScene(mScene1);
	}
}
```
How you implement these methods and what you do with them has a lot of possibilities. Hopefully this information will help you through the transition from old to new and provide you with the information necessary to begin exploring the new scene capabilities. 