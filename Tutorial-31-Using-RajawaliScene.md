Rajawali has recently gained a powerful new tool: `RajawaliScene`. 

`RajawaliScene` handles managing all the contents of a 3D scene, but relies on `RajawaliRenderer` to manage the OpenGL context. This means that `RajawaliRenderer` no longer has a list of `BaseObject3D` children which you populate. To ease the transition, and for those people who want to create simple scenes, some default behavior has been added so that things happen _automagically_.

`RajawaliRenderer`'s constructor will automatically instantiate and select a `RajawaliScene` and `RajawaliScene` will automatically instantiate and select a `Camera`. The former API in `RajawaliRenderer` related to adding items to the scene has been retained, though redirected to the currently displayed scene. 

 `RajawaliScene` is completely thread safe and allows for adding, removing, and replacing of `Animation3D` animations, `BaseObject3D` children, `Camera` objects, `IPluginRenderer` objects at anytime.