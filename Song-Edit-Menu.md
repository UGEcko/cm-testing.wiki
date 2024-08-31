# Song Edit Menu
This page covers the vital methods that make up the edit menu ( Those being the "Open Editor" button, "Save" button, and more).

## Info Panel

### Save & Delete Buttons
The Save button relies on the `SaveToSong` method, while the Delete Button relies on the `DeleteMap` method ( Both being in the `SongInfoEditUI` class located on the `Canvas` parent object. )
Diving deeper into `SaveToSong`; I see it temporarily edits `Song` (The `BeatSaberSong` class which will be covered later), and fills in potentially modified fields. It then saves the song by calling `Song.SaveSong();`. After this, it performs updates to the duration cache and triggers validation checks for the cover and audio file.

As for the `DeleteMap` method; it simply creates a DialogBox to ask the user if they are sure to delete the map. This will trigger another method (`HandleDeleteMap`), and if the user selects the delete button, it will simply move the Song Directory to the Recycle Bin, and returning to the song list.

<hr>

## Diff Panel

### Open Editor Button
The Open Editor Button relies on the `EditMapButtonPressed` method in the `SongInfoEditUI` class.
The first half is checkers for displaying warnings if you have certain options disabled, this will result in warnings. Next, it will call the `HandleEditMapButtonPressed` method. This method passes in an integer (`r`), which represents which button the user presses. This UI will usually only popup if you have unsaved changes (Like an unsaved difficulty). `r` is 0 to 2 left to right. The **Save** button is `0`, while **Cancel** is 2. If `r` is 0 (Save Button), it will save any changes to the song. Then, if r is **NOT** 2 (cancel button), it will proceed to set some properties, and load the Mapper scene. You will also notice there is a `map == null` checker that will make sure the map isn't null, and if it is it will notify the user.
