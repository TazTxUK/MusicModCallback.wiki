MusicAPI determines what track to use for a special room by looking up the room's type and finding the string track name from `MusicAPI.Data.Rooms[RoomType]`. Every special room has a track assigned, even if that track has no music IDs. In `tracks.lua`, `ROOM_CURSE` for example, is a completely empty track.

There are two methods for adding music IDs to tracks. Adding the IDs into the track itself using `MusicAPI.TrackAddMusic`, or by using an OnMusic callback. A caveat with callbacks is that if a track isn't playable, i.e. it has no music IDs, MusicAPI will fall back to another track before it gets to a callback. (This might be changed in the future).

## Adding music IDs to a track

```lua
MusicAPI.TrackAddMusic(string track_name, Music ...)
```
Any IDs given from the 2nd argument on will be added to the track with the given **track_name**. Added means that existing IDs still remain, and the API will choose an ID at random. Adding a music ID that the track already has will do nothing.

```lua
MusicAPI.TrackSetMusic(string track_name, Music ...)
```
Sets the IDs for **track_name** to be the given Music IDs.

```lua
MusicAPI.TrackRemoveMusic(string track_name, Music ...)
```
Removes given IDs from a track.

```lua
MusicAPI.TrackResetMusic(string track_name)
```
Resets the Music IDs for the track to be what they were when the track was first created.

## Using callbacks

Here's an example showing the replacement of the secret room jingle.
```lua
MusicAPI.AddOnMusicCallback(function(track_name, music_id)
        if track_name == "JINGLE_SECRET_ROOM" then
                return Isaac.GetMusicIdByName("my custom jingle")
        end
end)
```

## Examples
Let's say one wants to make a mod that adds additional jingles for the treasure room. The treasure room jingle track is called `"JINGLE_TREASURE_ROOM"`, and the jingles have been added to music.xml with the names: treasure jingle extra 1, trasure jingle extra 2, etc. To add them all to the track, one would do:
```lua
local j1 = Isaac.GetMusicIdByName("treasure jingle extra 1")
local j2 = Isaac.GetMusicIdByName("treasure jingle extra 2")
local j3 = Isaac.GetMusicIdByName("treasure jingle extra 3")
MusicAPI.TrackAddMusic("JINGLE_TREASURE_ROOM", j1, j2, j3)
```
Everytime the player goes into a treasure room for the first time, they could hear the normal game's jingles, or the extra ones added here. If the modder wants to fully replace them instead, they could do
```lua
MusicAPI.TrackRemoveMusic("JINGLE_TREASURE_ROOM", Music.MUSIC_JINGLE_TREASUREROOM_ENTRY_0, Music.MUSIC_JINGLE_TREASUREROOM_ENTRY_1, Music.MUSIC_JINGLE_TREASUREROOM_ENTRY_2, Music.MUSIC_JINGLE_TREASUREROOM_ENTRY_3)
MusicAPI.TrackAddMusic("JINGLE_TREASURE_ROOM", j1, j2, j3)
```
You could also use `MusicAPI.TrackSetMusic`, however that would remove modded jingles added by others. For the most compatability, use `MusicAPI.TrackRemoveMusic` and `MusicAPI.TrackAddMusic`.

Here's an example using a callback.
```lua
local myJingles = {
        Isaac.GetMusicIdByName("treasure jingle extra 1"),
        Isaac.GetMusicIdByName("treasure jingle extra 2"),
        Isaac.GetMusicIdByName("treasure jingle extra 3")
}

MusicAPI.AddOnMusicCallback(function(track_name, music_id)
        if math.random(1,5) == 5 then
                -- A 1 in 5 chance of playing a custom jingle
                return myJingles[math.random(#myJingles)]
        end
end, "JINGLE_TREASURE_ROOM")
```