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
This controller controls auto saving of maps. The class consists of properties such as the max autosaves count. Most of the action happens in the `Start`, `Update`, and `Save` methods. On The `Start` method, it initializes the `autoSaveToggle` property, and registers the autosaves to the class by looping through every autosave directory if there are any. In the `Update` method, it seems to be a bit of a mess, however focusing on the lower part, you notice `t` is incremented by `deltaTime`, and if `t` is larger than the `autoSaveInterval`, it will set `t` back to 0 and autosave.

### Editor Scale Controller
**Will be covered soon or never.**

### Select Object On Grid
This class seems to be unfinished/unused. It adds a delegate to the `ObjectWasSelectedEvent` event to `ObjectSelected`, which is empty.

### Selection Controller
The selection controller is a really fun and interesting method to go over. This method manages all selected, copied, and deleted objects. You will notice it has lists (`HashSet` in this case) of selected and copied objects. It also has actions for `ObjectWasSelectedEvent`, `SelectionChangedEvent`, and `SelectionPastedEvent`. These can be used in delegates and data passed into methods for further modification. You will also notice this class also manages the colors of selected and copied events (teal and green). 

Starting off, we will look into the `Select` method. This method will handle the selection of one object (Shift + Click). This is a fairly simple method as all this does is add the object to the `SelectedObjects` property, sets the outline color or the object in the editor, and Invoke the events if told to do so.

Looking at `SelectBetween` now, this method handles multiple objects when selecting (Ctrl + Scroll). It is also fairly simple, it works the same as Select, but it includes an extra step of iterating through every event in the difficulty, and if those events are a higher or equal beat to the first object, and a lower or equal beat to the last object, it will add it to the selection array. It will then set the outline color, and invoke `ObjectWasSelectedEvent` if told to do so. 

`Deselect` is another method that runs when you deselect an object. It will simply remove the object from the `SelectedObjects` list, set the outline visibility to false, and invoke `SelectionChangedEvent`. The same goes for `DeselectAll`. It iterates through every selected object, and passes the object through the `Deselect` method.

`Delete` is a method that deletes an object from the difficulty. `SelectedObjects` gets passed into this method and deletes them by the `DeleteObject` method in the `BeatmapObjectContainerCollection`.

`Copy` is a method that handles copying objects in the difficulty. It simply checks if there are `SelectedObjects`, clears the `CopiedObjects` List, it then filters the `SelectedObjects` list by `JsonTime`, then iterates through that and sends it to the `CopiedObjects` list. It also checks if the user used cut (ctrl + X) instead of copy, which would just delete the object(s) after copying.

`Paste` is a method similar to `Copy`, However, its reversed, and includes a lot more logic to make sure everything is ordered properly, and nothing overlaps. It starts off by calling `DeselectAll` to deselect all selected objects. It then iterates through the `CopiedObjects` list, creates a new event with the same properties of the event, but with the modified `JsonTime`. 
(It also performs checks if the object is a slider, which contains `TailJsonTime` which should also be offsetted),
then it adds the object to the `Pasted` list. Next, it iterates through the `Pasted` list, spawns it, and selects it (adds to the `SelectionList`). (Some extra logic is not covered here).



### Keybinds Controller
**Will be covered soon or never.**

### Note Lanes Controller
`Note Lanes Controller` is a class that manages the amount of note lanes in the editor (by default is 4). Since there is a setting for the amount of note lanes, the `Start` method will add a listener using `Settings.NotifiyBySettingName` to add `UpdateNoteLanes` to run and pass the value when the setting is changed. `UpdateNoteLanes` works by taking in the value, parsing it, and it performs some logic to change the lanes amount. First, if the amount is less than 4 (default), it will return and not do anything. Next, it will make sure `noteLanes` is even, because an odd number results in the outer grids being cut in half. It then sets the `notePlacementGridChild` size to `noteLanes / 2`, and sets the `NoteGrid` class scale accordingly.


### Lightshow Controller
LightshowController is a class that manages the objects of the editor when you enter LightShow mode. By default, the `Moveable Grid` and `Rotating` parent (Grids) are in here. So simply it just toggles the activity status of everything in the `thingsToToggle` array in the `OnToggleLightshowMode` along with `UpdateLightshow` methods.

### Beatmap Action Container
**Guaranteed to be documented soon.**

### Pause Toggle Lights
**Likely to be documented soon.**

### Box Selection Placement Controller
**Likely to be documented soon.**

<hr>

## Level Loader
This object contains all of the class components for loading the map into the editor.

### Load Inital Map
This class handles the loading of the difficulty into the editor. It works with `MapLoader` to do this. Looking into `LoadMap`, we see the method performs some checks such as checking if the map is not null, and it doesn't proceed until the `Audio Time Sync Controller` is initialized. After, it sets the global properties of `song` and `diff` to the `BeatSaberSongContainer` `Song` and `DifficultyData`. Moving on, we see the method then attempts to load any custom Platforms, and checks if the difficulty supports directional movement. Later, it also checks if the descriptor colors do not equal the default environments colors, and if they do not, they get set to the platforms colors. Finally, `loader.UpdateMapData` is called to update the loaders data, its then refreshed, and `LevelLoadedEvent` is invoked.

### Map Loader
The Map Loader class handles loading data into the objects corresponding grid container. Starting with `UpdateMapData`, this simply sets the global map property, and converts bpm to official. `HardRefresh` uses `LoadObjects` to load specific beatmap objects to the grid containers. Then it refreshes the manager tracks. Lastly, `LoadObjects` is what loads the beatmap objects into the grid containers. It takes in a List of the objects where the objects type is inherited from `BaseObject`. `Collection` is the grid container that the object corresponds to (Notes would sent to the `Note Grid Container`, Events would be sent to the `Event Grid Container`). It will perform a check to see if the collection isn't null, then it will sort, and set the `MapObjects` of the container to the collection objects. It will then go through and check if its an event or customEvent and do appropriate action.

## Auto Time Sync Controller
The Audio Time Sync Controller is a class that many classes of CM use as this handles timing in CM. 
Starting off, looking at `CurrentJsonTime`, you can get or set it. When setting, it will set the `currentJsonTime` to that value, and set the `currentSongBpmTime` to the value fed through a converter. It will set `currentSeconds`, then it will call `ValidatePosition`, then `UpdateMovables`. 

(`currentSongBpmTime` and `currentSeconds` are properties of the class aswell, and they can be get/set through the same way, just a difference in converting.)

Now moving to Start. This is used to declare that Audio Time Sync Controller (atsc) is initialized, and the process. This mostly consists of setting the audio source to the proper clips and sources. It also adds listeners to the Song Speed and SongVolume settings in which UpdateSong(Speed/Volume) would be called. Finally, initialized is set to true.

On Update, we see it tracks the time by taking the current seconds and adding audioLatencyCompensation, along with the timeSpeed to adjust for speed. It then sets CurrentSeconds by adding its current value by deltaTime, aswell as the previous calculations.

(Finish)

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





