# Mapper 
This is the page that covers everything that may be important in the mapper scene.


## Camera Manager
The camera manager is an object/class that manages the editor camera. This class consists of a simple method that lets you select between cameras (Editing and Playing cameras/modes). This is done very simply by setting the selected/active camera enabled state to false, setting the selectedCamera property to the new camera, and setting its enabled state to true. The editing camera is set to the active camera by default. All cameras that you are to switch to should be defined and set here.

# MapEditor Camera
The MapEditor is one of the 2 cameras that ChroMapper comes with by default. (The other being the Player Camera). All cameras in the Editor should have a `Camera Controller` component which controls and manages them for the editor. 

## Camera Controller (Class)
Like mentioned previously; the Camera Controller class is attached to all Cameras in the editor. This class includes many properties (Many of which being position/rotation presets for the 2 default cameras, camera movement speed, mouse sensitivity, and more.)

### Universal Additional Camera Data 
Idk what this is lmao

### Audio Util
Doesnt seem *that* important to document...

### Camera Position To Chunk 
Something with ChroMappers Intersections raycasting system.



