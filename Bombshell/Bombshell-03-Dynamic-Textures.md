# Dynamic Textures
(Just dumping information here at the moment, this will be more coherent)


## Animated GIF Textures
[[/images/rotate_gif.gif|Animated Checkerboard GIF]]

An animated GIF file comprises a number of frames that are displayed in succession, 
By default, sequence of frames is displayed only once, in the 1990s the Netscape Application Block
specifies the number of times the sequence of frames should be played. (The value 0 signifies 
continuous display.) the `AnimatedGIFTexture`
supports the NAB, though it is not strictly part of the GIF89a specification. 

```java
        protected void initScene() {
            try {
                DirectionalLight key = new DirectionalLight(-3,4,5);
                getCurrentScene().setBackgroundColor(Color.BLUE);
                key.setPower(5.0f);
                getCurrentScene().addLight(key);

                texture = new AnimatedGIFTexture("checkerboard", R.drawable.rotate_gif);

                Material material = new Material();
                material.addTexture(texture);
                material.setColorInfluence(0);
                material.setDiffuseMethod(new DiffuseMethod.Lambert());
                material.setAmbientColor(Color.LTGRAY);
                material.enableLighting(true);

                Object3D obj = new Cube(2);
                obj.setMaterial(material);
                getCurrentScene().addChild(obj);

                getCurrentCamera().setPosition(3,4,5);
                getCurrentCamera().setLookAt(obj.getPosition());

            } catch (Exception e) {
                Log.d(getLocalClassName(), e.getMessage());
            }
        }
```

To animate the GIF, the `AnimatedGIFTexture.update()` method needs to be called at render time:

```java
        protected void onRender(long ellapsedRealtime, double deltaTime) {
            super.onRender(ellapsedRealtime, deltaTime);
            try {
                texture.update();
            } catch (Exception e) {
                Log.d(getLocalClassName(), e.getMessage());
            }
        }
```

## Sprite Sheet Material Plugin
[[/images/rotate_sheet.png|Checkerboard Spritesheet]]

A sprite sheet is an image containing a collection of smaller images packed together. 
A sub-image is drawn by adjusting texture coordinates to pick each image out of the sheet. 

```java
        protected void initScene() {
            try {
                DirectionalLight key = new DirectionalLight(-3,4,5);
                getCurrentScene().setBackgroundColor(Color.BLUE);
                key.setPower(5.0f);
                getCurrentScene().addLight(key);

                Texture texture = new Texture("checkerboard", R.drawable.rotate_sheet);
                plugin = new SpriteSheetMaterialPlugin(8,8,60, 64);
                plugin.play();

                Material material = new Material();
                material.addTexture(texture);
                material.setColorInfluence(0);
                material.setDiffuseMethod(new DiffuseMethod.Lambert());
                material.setAmbientColor(Color.LTGRAY);
                material.addPlugin(plugin);
                material.enableLighting(true);

                Object3D obj = new Cube(2);
                obj.setMaterial(material);
                getCurrentScene().addChild(obj);

                getCurrentCamera().setPosition(3,4,5);
                getCurrentCamera().setLookAt(obj.getPosition());

            } catch (Exception e) {
                Log.d(getLocalClassName(), e.getMessage());
            }
        }
```

## Video Textures
[[/images/rotate_webm.webm|Animated Checkerboard Video]]

~~[android.media.MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer)~~
 is a class used to control playback of video files.

```java
    class VideoTextureRenderer extends Renderer {
        private MediaPlayer mMediaPlayer;
        private StreamingTexture mVideoTexture;

        public VideoTextureRenderer(Context context) {
            super(context);
        }

        @Override
        protected void initScene() {
            try {
                getCurrentScene().setBackgroundColor(Color.BLUE);

                DirectionalLight key = new DirectionalLight(-3,4,5);
                key.setPower(5.0f);
                getCurrentScene().addLight(key);

                mMediaPlayer = MediaPlayer.create(getContext(), R.raw.checkerboard02);
                mMediaPlayer.setLooping(true);
                mVideoTexture = new StreamingTexture("rotatingBoards", mMediaPlayer);

                Material material = new Material();
                material.setColorInfluence(0);
                material.addTexture(mVideoTexture);

                Object3D obj = new Cube(2);
                obj.setMaterial(material);
                getCurrentScene().addChild(obj);

                getCurrentCamera().setPosition(3,4,5);
                getCurrentCamera().setLookAt(obj.getPosition());

                mMediaPlayer.start();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }

        @Override
        protected void onRender(long elapsedRealtime, double deltaTime) {
            super.onRender(elapsedRealtime, deltaTime);
            mVideoTexture.update();
        }

        @Override
        public void onPause() {
            super.onPause();
            if (mMediaPlayer != null)
                mMediaPlayer.pause();
        }

        @Override
        public void onResume() {
            super.onResume();
            if (mMediaPlayer != null)
                mMediaPlayer.start();
        }

        @Override
        public void onRenderSurfaceDestroyed(SurfaceTexture surfaceTexture) {
            super.onRenderSurfaceDestroyed(surfaceTexture);
            mMediaPlayer.stop();
            mMediaPlayer.release();
        }

        @Override
        public void onOffsetsChanged(float xOffset, float yOffset, float xOffsetStep, float yOffsetStep, int xPixelOffset, int yPixelOffset) {

        }

        @Override
        public void onTouchEvent(MotionEvent event) {
        }
    }
```
