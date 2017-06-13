# SIMPLE MATERIAL
A basic material is just a color or a texture without any lighting enabled. This renders a green cube:
```
Material simple = new Material();
simple.setColor(Color.GREEN);
mCube.setMaterial(simple);
```
This renders a textured cube:
```
Texture texture = new Texture("unique_identifier", R.drawable.mytexture);
Material simple = new Material();
simple.addTexture(texture);
mCube.setMaterial(simple);
```

# LAMBERT MATERIAL
Use this material to emulate diffusely reflecting surfaces. 
See [this article](https://en.wikipedia.org/wiki/Lambertian_reflectance) on Wikipedia.
```
DirectionalLight mLight = new DirectionalLight(3,3,3);
getCurrentScene().addLight(mLight);

Material lambert = new Material();
lambert.setColor(Color.YELLOW);
lambert.setDiffuseMethod(new DiffuseMethod.Lambert());
lambert.enableLighting(true)

mCube.setMaterial(lambert);
```

# PHONG MATERIAL
Use this material to get nice specular highlights. See [this article](http://en.wikipedia.org/wiki/Phong_shading) on Wikipedia.
```
DirectionalLight mLight = new DirectionalLight(3,3,3);
getCurrentScene().addLight(mLight);

Material phong = new Material();
phong.setColor(Color.YELLOW);
phong.setSpecularMethod(new SpecularMethod.Phong());
phong.enableLighting(true)

mCube.setMaterial(lambert);
```

# IMAGE MAPPING
Image maps can be applied to materials to simplify alpha, specular, and normal mapping.

Here is an example of how mapping is utilized:
```
Texture texture = new Texture("drawableTexture", R.drawable.texture);
NormalMapTexture normalMap = new NormalMapTexture("normalMap", R.drawable.normal);
SpecularMapTexture specularMap = new SpecularMapTexture("specularMap", R.drawable.specular);
AlphaMapTexture alphaMap = new AlphaMapTexture("alphaMap", R.drawable.alpha);

Material myMappedMaterial = new Material();
myMappedMaterial.addTexture(texture);
myMappedMaterial.addTexture(normalMap); //RGB normal map
myMappedMaterial.addTexture(specularMap); //Black and white alpha map where white is shiny
myMappedMaterial.addTexture(alphaMap); //Black and white alpha map where white is opaque

Object3D mObject = new Cube();
mObject.setMaterial(myMappedMaterial);
getCurrentScene().addChild(mObject);
```

# ENVIRONMENT CUBE MAP MATERIAL
This is a reflective material. It requires 6 textures. Check [this Wikipedia article](http://en.wikipedia.org/wiki/Reflection_mapping) for more information.
```
Bitmap[] textures = new Bitmap[6];

String ns = "com.mynamespace.myapp:drawable/";
String dns = "com.mynamespace.myapp";
String prefix = "";

textures[0] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_posx", null, dns));
textures[1] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_negx", null, dns));
textures[2] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_posy", null, dns));
textures[3] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_negy", null, dns));
textures[4] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_posz", null, dns));
textures[5] = BitmapFactory.decodeResource(mContext.getResources(), mContext.getResources().getIdentifier(ns + prefix + "_negz", null, dns));

TextureInfo tInfo = mTextureManager.addCubemapTextures(textures);

CubeMapMaterial mat = new CubeMapMaterial();
mat.addTexture(tInfo);
mCube.setMaterial(mat);

DirectionalLight light = new DirectionalLight();
light.setPosition(3, 5, -3);
mCube.addLight(mLight);
```
# ENVIRONMENT SPHERE MAP MATERIAL
This one is more economic then the cube map material. It requires one reflection texture only.
It can be combined with either a color:
```
SphereMapMaterial material = new SphereMapMaterial();
material.setSphereMapStrength(2);
material.setUseColor(true);

Bitmap sphereMap = BitmapFactory.decodeResource(mContext.getResources(), R.drawable.my_sphere_map);

myObject.setMaterial(material);
myObject.setColor(0xFF999999);
myObject.addLight(mLight);
myObject.addTexture(mTextureManager.addTexture(sphereMap, TextureType.SPHERE_MAP));
```
… or it can be combined with a normal diffuse texture:
```
SphereMapMaterial material = new SphereMapMaterial();
material.setSphereMapStrength(.4f);

Bitmap sphereMap = BitmapFactory.decodeResource(mContext.getResources(), R.drawable.my_sphere_map);
Bitmap texture = BitmapFactory.decodeResource(mContext.getResources(), R.drawable.my_texture);

myObject.setMaterial(material);
myObject.setColor(0xFF999999);
myObject.addLight(mLight);
myObject.addTexture(mTextureManager.addTexture(sphereMap, TextureType.SPHERE_MAP));
myObject.addTexture(mTextureManager.addTexture(texture, TextureType.DIFFUSE));
```
# BUMP MAP/NORMAL MAP MATERIAL
See https://github.com/MasDennis/Rajawali/wiki/Tutorial-14-Bump-Normal-Mapping

# PARTICLE MATERIAL
See https://github.com/MasDennis/Rajawali/wiki/Tutorial-11-Particles

# CUSTOM MATERIAL/GLSL SHADER
See https://github.com/MasDennis/Rajawali/wiki/Tutorial-09-Creating-a-Custom-Material---GLSL-Shader

# TOON/CEL MATERIAL
For a nice cartoon-style effect. Read more about this in [this Wikipedia article](http://en.wikipedia.org/wiki/Cel-shaded_animation).

```
ToonMaterial toonMat = new ToonMaterial();
toonMat.setToonColors(0xffffffff, 0xff000000, 0xff666666, 0xff000000);
myObject.setMaterial(toonMat);
myObject.addLight(mLight);
```
