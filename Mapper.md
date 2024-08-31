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



# Editor
A VERY lengthy gameobject. This object contains many components, and many objects with many components. Since everything in here has a lot of moving parts and dependencies of each other, I will try to locate the base and move up.

### Auto Save Controller
This controller controls auto saving of maps. The class consists of properties such as the max autosaves count. Most of the action happens in the `Start`, `Update`, and `Save` methods. On The `Start` method, it initializes the `autoSaveToggle` property, and registers the autosaves to the class by looping through every autosave directory if there are any. In the `Update` method, it seems to be a bit of a mess, however focusing on the lower part, you notice `t` is incremented by `deltaTime`, and if `t` is larger than the `autoSaveInterval`, it will set `t` back to 0 and autosave. (TODO: Explain the save Method)

### Editor Scale Controller

### Select Object On Grid

### Selection Controller

### Keybinds Controller

### Note Lanes Controller

### Lightshow Controller

### Beatmap Action Container

### Pause Toggle Lights

### Box Selection Placement Controller

<hr>

## Level Loader

## Auto Time Sync Controller

## Song Speed Controller

## Grid Rendering Controller

## Time Mapping Controller

## Input

## Rotation Controller

## Platform Toggle Disablable Objects

## Waveform

## Moveable Grid

## Rotating

## Camera Animation (Noodle Implementation)

## Vertical Grid Callback

## Spawn Callback

## Despawn Callback

## Beat Saber Cut Sound Callback

<hr>

# Map Editor UI

<hr>

ReUsable prefabs, Geometry, Noodle, Animations





