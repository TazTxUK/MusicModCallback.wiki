`MusicAPI.State` is a table that stores information about a current situation, such as a boss fight, a challenge room, or anything where the music will have to react to an event in the game, such as a boss defeat.

It's possible to use these states in situations where they are not intended, and it is possible to prevent these states from being initiated.

For example, let us assume that a modder added a surprise miniboss to a room without the miniboss room type, but wanted to recreate the feel of a miniboss room. Instead of manually checking the game's state and updating the music accordingly, the modder can use `MusicAPI.StartMinibossState(string theme, string end_jingle)`, and MusicAPI will handle it for them. Note how any track name can be used for the arguments, allowing the miniboss theme to be whatever the modder wants. These arguments can also be omitted, and defaults will be used.

States are always cleared upon changing rooms.