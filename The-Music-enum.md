In order to prevent the game from playing music when it shouldn't, MusicAPI tricks the game by removing all of the music from the game using resources/music.xml, and re-adds them through content/music.xml, which assigns them IDs beyond what the game uses.

The Music enum has been redefined to fit these values.

**WARNING:** The Music enum is incorrect before MusicAPI loads. If you have an important API-like mod that runs before it, beware of this.