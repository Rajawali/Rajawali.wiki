# (Anchor Steam) Materials
(Just dumping information here at the moment, this will be more coherent)

## Creating a color material without using lighting

[[/images/color_without_lighting.png|color without lighting]]

No lights, no textures, just a color.

```java
Material material = new Material();
material.setColor(Color.GREEN);
// or
material.setColor(0xff009900); 
```

## Creating a color material with diffuse lighting

[[/images/color_diffuse_lighting.png|Material with diffuse lighting]]

Using a light, a color and the Lambertian diffuse model.

```java
Material material = new Material();
material.setColor(0xff009900);
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Lambert());
```

## Creating a color material with diffuse lighting and specular highlights

[[/images/color_diffuse_specular.png|Material with diffuse lighting and specular highlights]]

Using a light source, a color, Lambertian diffuse model and Phong specular highlights.

```java
Material material = new Material();
material.setColor(0xff009900);
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Lambert());
material.setSpecularMethod(new SpecularMethod.Phong());
```

## Using a diffuse texture

[[/images/texture_without_lighting.png|Diffuse texture]]

No lights, just a single diffuse texture.

```java
Material material = new Material();
// -- The first parameter is compulsory and needs to be unique and
//    has the same restrictions as any Java variable.
material.addTexture(new Texture("earth", R.drawable.land_shallow_topo_2048));
material.setColorInfluence(0);
```

## Mixing diffuse texture with color

[[/images/texture_color_mix.png|Diffuse texture mixed with a color]]

50% diffuse texture, 50% blue color

```java
Material material = new Material();
material.setColor(Color.BLUE);
Texture texture = new Texture("earth", R.drawable.land_shallow_topo_2048);
// -- Use 50% of the texture
texture.setInfluence(.5f);
// -- Use 50% blue
material.setColorInfluence(.5f);
material.addTexture(texture);
```

## Using a diffuse texture with diffuse lighting and specular highlights

[[/images/texture_diffuse_specular.png|Texture with diffuse lighting and specular highlights]](http://www.rozengain.com/files/RajawaliWiki/as_materials_006.jpg)

Texture, Lambertian diffuse method, Phong specular highlights.

```java
Material material = new Material();
material.addTexture(new Texture("earth", R.drawable.land_shallow_topo_2048));
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Lambert());
material.setSpecularMethod(new SpecularMethod.Phong());
material.setColorInfluence(0);
```

## Mixing two diffuse textures

[[/images/two_texture_mix.png|Mixing two textures]]

Mixing two textures, 50% influence each.

```java
Material material = new Material();
Texture texture1 = new Texture("earth", R.drawable.land_shallow_topo_2048);
// -- Use 50% of this texure
texture1.setInfluence(.5f);
material.addTexture(texture1);
Texture texture2 = new Texture("manila", R.drawable.cloud_combined_2048);
// -- Use 50% of this texture
texture2.setInfluence(.5f);
material.addTexture(texture2);
material.setColorInfluence(0);
```

## Using a normal map

[[/images/texture_normal_map.png|Using a normal map]]

A diffuse texture, a normal map texture, Lambertian diffuse method and Phong specular highlights.

```java
Material material = new Material();
material.addTexture(new Texture("earth", R.drawable.land_shallow_topo_2048));
material.addTexture(new NormalMapTexture("earthNormal", R.drawable.pattern_normal_map));
// -- Note that you can also set the normal map's strength through the setInfluence(float) setter
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Lambert());
material.setSpecularMethod(new SpecularMethod.Phong(0xeeeeee, 200));
material.setColorInfluence(0);
```

## Repeating textures

[[/images/texture_repeat.png|Texture repeating]]

Repeating a texture 4 times in the U/X direction and 4 times in the V/Y direction.

```java
Material material = new Material();
Texture texture = new Texture("earth", R.drawable.land_shallow_topo_2048);
texture.setWrapType(ATexture.WrapType.REPEAT);
// -- Repeat 4 times in the U/X direction and 4 times in the V/Y direction
texture.setRepeat(4, 4);
material.addTexture(texture);
material.setColorInfluence(0);
```

## Texture offset

[[/images/texture_offset.png|Texture offset]]

Set the texture offsets in the U/X directions and V/Y directions. These are normalized coordinates so they represent a 50% shift in the U/X direction and a 30% shift in the V/Y direction.

```java
Material material = new Material();
Texture texture = new Texture("earth", R.drawable.land_shallow_topo_2048);
// -- This has to be set explicitly because of shader optimization considerations
texture.enableOffset(true);
// -- Set the offsets in the U/X directions and V/Y directions. These are normalized coordinates so
//    they represent a 50% shift in the U/X direction and a 30% shift in the V/Y direction.
texture.setOffset(.5f, .3f);
// -- Note that the offset can be animated by changing the values on each frame in the onDrawFrame()
//    method in your renderer class.
material.addTexture(texture);
material.setColorInfluence(0);
 ```

## Environment Cube Map
[Refection maps](https://en.wikipedia.org/wiki/Reflection_mapping) six face images onto an object, as if the textures were mapped to a cube faces surrounding the object.  
[Cube Mapping](https://en.wikipedia.org/wiki/Reflection_mapping#Cube_mapping) enables objects to simulate reflecting incident illumination from the surrounding environment.

[[/images/envcubemap.png|Environment Sphere Map from 6 face images]]

This requires six textures. Use a sphere map if your resources are limited.
[[/images/cubemapfaces.png|Six textures for a cube map]]

```java
Material material = new Material();
int[] cubemaps = new int[6];
cubemaps[0] = R.drawable.posx;
cubemaps[1] = R.drawable.negx;
cubemaps[2] = R.drawable.posy;
cubemaps[3] = R.drawable.negy;
cubemaps[4] = R.drawable.posz;
cubemaps[5] = R.drawable.negz;
CubeMapTexture texture = new CubeMapTexture("cubemaps", cubemaps);
texture.isEnvironmentTexture(true);
material.addTexture(texture);
```

## Environment Sphere Map
[Refection maps](https://en.wikipedia.org/wiki/Reflection_mapping) a polar image to an object, as if the polar image was mapped to two hemispheres surrounding the object.  
[Sphere Mapping](https://en.wikipedia.org/wiki/Reflection_mapping#Sphere_mapping) enables objects to simulate reflecting incident illumination from the surrounding environment.

[[/images/env_sphere_map.png|Environment Cube Map Combined With Color and a Diffuse Texture]]

```
SphereMapTexture texture = new SphereMapTexture("env", R.drawable.polar1);
texture.isEnvironmentTexture(true);
Material material = new Material();
material.addTexture(texture);
material.setColorInfluence(0);
```
Reflection mapping on shapes other than a sphere:
[[/images/reflection_mapped_shapes.png|Reflection mapping on shapes other than a Sphere]]

## Reflection simulation example rendered within a Skybox  
Reflection simulated by an Environment Cube Map Combined With Color and a Diffuse Texture

[[/images/env_cubemap_with_color_diffuse_skybox.png|Reflection simulated by an Environment Cube Map Combined With Color and a Diffuse Texture]]

```
int[] faces = {
    R.drawable.sky_4,
    R.drawable.sky_2,
    R.drawable.sky_6,
    R.drawable.sky_5,
    R.drawable.sky_1,
    R.drawable.sky_3
};
CubeMapTexture cubeMapTexture = new CubeMapTexture("env", faces);
cubeMapTexture.setInfluence(.4f);
cubeMapTexture.isEnvironmentTexture(true);

Texture texture = new Texture("gneiss", R.drawable.gneiss);
texture.setInfluence(.4f);

Material material = new Material();
// -- use 20% plain cyan color
material.setColor(Color.MAGENTA);
material.setColorInfluence(.2f);
material.addTexture(cubeMapTexture);
material.addTexture(texture);
```

### Diffuse Texture & Specular Map

[[/images/texture_specular_map.png|Diffuse Texture & Specular Map]]

```java
Material material = new Material();
// -- add a diffuse texture
material.addTexture(new Texture("earth", R.drawable.land_shallow_topo_2048));
// -- add a specular map
material.addTexture(new SpecularMapTexture("earthSpec", R.drawable.circuit_specular));
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Lambert());
material.setSpecularMethod(new SpecularMethod.Phong(0xeeeeee, 200));
material.setColorInfluence(0);
```

### Diffuse Texture, Specular Map & Normal Map

[[/images/texture_specular_normal_map.png|Diffuse Texture, Specular Map & Normal Map]]

```java
Material material = new Material();
// -- add a diffuse texture
material.addTexture(new Texture("earthDiff", R.drawable.land_shallow_topo_2048));
// -- add a specular map
material.addTexture(new SpecularMapTexture("earthSpec", R.drawable.circuit_specular));
// -- add a normal map
material.addTexture(new NormalMapTexture("earthNorm", R.drawable.pattern_normal_map));
material.setColorInfluence(0);
```

### Diffuse Texture & Alpha Map

[[/images/texture_alpha_map.png|Diffuse Texture & Alpha Map]]

```java
Material material = new Material();
Texture texture = new Texture("earth", R.drawable.land_shallow_topo_2048);
material.addTexture(texture);

AlphaMapTexture alphaMap = new AlphaMapTexture("alphaMap", R.drawable.grid);
material.addTexture(alphaMap);
material.setColorInfluence(0);
```

### Toon Material

[[/images/toon_default.png|Toon Material]]

```java
Material material = new Material();
material.enableLighting(true);
material.setDiffuseMethod(new DiffuseMethod.Toon());
// or new DiffuseMethod.Toon(int color1, int color2, int color3, int color4);
```