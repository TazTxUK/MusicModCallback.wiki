There are 3 main callback types (not including legacy)

* OnTrack
* OnMusic
* OnPlay

**OnTrack** callbacks are called when adding a track to the queue. They are useful if you want to switch out one track for another. For example, let's say you add a new special room type that has a chance of replacing a shop (let's call it a golden shop). You would add a new track for your room, and then add a callback that looks for the track "ROOM_SHOP" and replaces it with the one you added. (You can call the track whatever you want, it may even be a good idea to put your username or your mod's name in it.)

In the example below, I'm also going to add a jingle for the first visit, like a treasure room.
```lua
MusicAPI.AddTrack("ROOM_GOLDEN_SHOP", {
        Music = Isaac.GetMusicIdByName("custom golden shop theme"),
        Flags = {"ROOM", "MY_CUSTOM_FLAG"}
})

MusicAPI.AddTrack("JINGLE_GOLDEN_SHOP", {
        Music = Isaac.GetMusicIdByName("custom golden shop jingle"),
        Flags = {"JINGLE", "MY_CUSTOM_FLAG"}
})

MusicAPI.AddOnTrackCallback(function(track, state)
        if track == "ROOM_SHOP" and RoomIsGoldenShop() then --RoomIsGoldenShop defined somewhere else in the mod
                return "ROOM_GOLDEN_SHOP"
        end
end)
```