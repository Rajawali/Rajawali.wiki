## Overview

In the past, the addition, removal or replacement of various items in the library such as objects, cameras and textures had potentially serious thread safety issues and required various work a rounds by the developer to get them to occur safely. 

## The Solution

A task queue has been implemented which is processed by the OpenGL thread at the start of `RajawaliRenderer.onDrawFrame()`, prior to any render calls. The following items are now handled by the queue:

 - Animations
 - BaseObject3D children
 - Cameras
 - Lights (WIP)
 - Textures (WIP)
 - Plugins

All of the following actions are supported:

 - Add (By appending or insert at index)
 - Add All (By collection of objects, appended)
 - Remove (By object or index)
 - Remove All (By collection of objects)
 - Replace (By object or index)
 - Clear all

To facilitate this an abstract class has been added: `AFrameTask`. As long as you use core Rajawali classes, everything should be handled for you automatically. One more notable exception to this rule is the plugin architecture. If your plugin extends `Plugin`, everything will work automatically. If instead you choose not to extend `Plugin` and only implement `IRendererPlugin` then you will need to make sure your plugin also extends `AFrameTask`. The abstract method `getFrameTaskType()` should return `AFrameTask.TYPE.PLUGIN` in this case.

The related member lists for these items are now all private to `RajawaliRenderer` and cannot be accessed by sub-classes. Should a need to see the contents of a list arrive, methods to create a shallow copy, check if an object exists, and get the count are retained where appropriate. Additionally, all methods such as `addChild(BaseObject3D child)` and `removeChild(BaseObject3D child)` have been removed and replaced with the following methods, which apply to all object types:

- `RajawaliRenderer.queueAddTask(AFrameTask task)`
- `RajawaliRenderer.queueAddAllTask(Collection<AFrameTask> tasks)`
- `RajawaliRenderer.queueRemoveTask(AFrameTask task)`
- `RajawaliRenderer.queueRemoveAllTask(Collection<AFrameTask> tasks)`
- `RajawaliRenderer.queueClearTask(AFrameTask.TYPE type)`
- `RajawaliRenderer.queueReplaceTask(AFrameTask old, AFrameTask new)`

Other more specific methods exist for things like inserting at an index or replacing at an index. If you need to use these methods the documentation in the Rajawali library for these methods should be pretty self explanatory. 

