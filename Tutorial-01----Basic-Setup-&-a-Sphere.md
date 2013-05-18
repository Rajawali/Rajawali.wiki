Create a new project in Eclipse (Right-click in Package Explorer and choose New > Project … Android Project). Use these values in the configuration screen:

* project name: `RajawaliTutorial1`
* the “Build Target” should be at least “2.2″
* application name: `RajawaliTutorial1`
* package name: `rajawali.tutorials`
* create activity: `RajawaliTutorial1Activity`
* Press “Finish”
* Clone or download a copy of the Rajawali source code
* Import the Rajawali project into Eclipse
* In your project's settings, [add a library reference](https://developer.android.com/tools/projects/projects-eclipse.html#ReferencingLibraryProject) to Rajawali

Go to [this page](https://github.com/MasDennis/Rajawali/wiki/Importing-Rajawali-and-RajawaliExamples) for a comprehensive guide about how to set up Rajawali.

Open the RajawaliTutorial1Activity class and change this line:
``` java
extends Activity
```
into
``` java
extends RajawaliActivity
```
Right click on the `rajawali.tutorials` package in the package explorer and choose “New > Class”. Name the class `RajawaliTutorial1Renderer` and choose `RajawaliRenderer` as the Superclass. Hit “Finish”.

Add the constructor and set the frame rate:

``` java
public RajawaliTutorial1Renderer(Context context)
{
	super(context);
	setFrameRate(60);
}
```
 
Override the `initScene()` method. This is where we’ll set up our 3D scene.
``` java
public void initScene() { }
```
Add a new class variable called `mLight` and add the following code to the `initScene()` method:

``` java
mLight = new DirectionalLight(1f, 0.2f, -1.0f); // set the direction
mLight.setPower(2);
```

Create a new folder under /res/ called drawable-nodpi and place your texture there.

Next we are going to create a simple sphere and a texture.
First add a class variable called `mSphere` of type Sphere and add this code to the `initScene()` method:
``` java
try {
	DiffuseMaterial material = new DiffuseMaterial();
	material.addTexture(new Texture(R.drawable.earthtruecolor_nasa_big));
	mSphere = new Sphere(1, 24, 24);
	mSphere.setMaterial(material);
	mSphere.addLight(mLight);
	addChild(mSphere); //Queue an addition task for mSphere
} catch (TextureException e) {
	e.printStackTrace();
}
```
Also set the position of the camera:
``` java
getCurrentCamera.setZ(4.2f);
```
The last thing to do is create an instance of this renderer in our main activity. Open the `RajawaliTutorial1Activity` class and add the `mRenderer` class variable:
``` java
private RajawaliTutorial1Renderer mRenderer; 
```
And finally, change the onCreate() method to:

``` java
@Override public void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	mRenderer = new RajawaliTutorial1Renderer(this);
	mRenderer.setSurfaceView(mSurfaceView);
	super.setRenderer(mRenderer);
}
```
Build and launch and behold the sphere!

Let’s make this a bit less boring and add some animation.
Go back to the `RajawaliTutorial1Renderer` class and override the `onDrawFrame()` method and add y-axis rotation:
``` java
@Override public void onDrawFrame(GL10 glUnused) {
	super.onDrawFrame(glUnused);
	mSphere.setRotY(mSphere.getRotY() + 1);
}
```
That’s it. Very basic tutorial here.
You can view the full source code [here] (https://github.com/MasDennis/RajawaliExamples/blob/master/src/com/monyetmabuk/rajawali/tutorials/RajawaliBasicExampleRenderer.java).