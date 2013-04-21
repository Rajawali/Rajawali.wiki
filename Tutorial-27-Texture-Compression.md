Rajawali includes support for various methods of texture compression. The most common type of texture compression is known as Ericsson Texture Compression and is available for all OpenGL ES 2.0 capable devices.

Texture compression is the easiest way to achieve performance gains and save memory space at the same time because the size of the texture in the case of ETC1 compression is about 6:1 ratio. The performance is gained even further by enabling mipmapping at the cost of extra 33% gain in memory usage (but lowering the memory bandwidth by fetching from smaller sized textures when needed).

