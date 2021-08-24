VNgine divides all audio into background music and sound effects. The difference being that background music is played in loop, while sound effects are played just once.

The root for all the audio files we specify is the audio directory inside the game's resources folder. We can create subdirectories inside to keep everything properly organized.

Using the template structure from the [Quickstart](https://github.com/Jose134/vngine/wiki/Quickstart) page:

- Project root/
  - engine/
  - game/
    - res/
      - audio/  <------ Inside this folder
      - img/
        - backgrounds/
        - cg/
        - characters/
    - game.json
  - index.html

## Background Music

We can play background music by using the ``playMusic`` property in a [Dialog Object](https://github.com/Jose134/vngine/wiki/Dialog-Object).

We can also set a track that will be played automatically when we go to the menu screen. For this we'll use the ``menuMusic`` property of our [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

Notice that web browsers may prevent elements with autoplay from playing unless the user consents to. This will result in the menu music not playing when we first load the game. Going into any other screen (like, for example, settings) and going back to the menu will make the music play.

Setting the music to an empty string will stop the currently playing music.

Here is an example from our demo game:
```js
...
dialog: [
    ...
    {
        "playMusic": "coolermusic.mp3" //This line
        "character": 3,
        "text": "See? It's that simple."
    },
    ...
]
...
```

## Sound Effects

Sound effects can be played in a similar way to music. For this we have to use the ``playEffect`` property in a [Dialog Object](https://github.com/Jose134/vngine/wiki/Dialog-Object).

Here is an example from our demo game:
```js
...
dialog: [
    ...
    {
        "changeCharacterPicture": [
            { "character": 3, "picture": 3}
        ],
        "playEffect": "explosion.wav", // This line
        "character": 3,
        "text": "Explooooosion!"
    },
    ...
]
...
```

## UI Sound Effects

By default, VNgine uses sounds from the [octave](https://github.com/scopegate/octave) library for its UI.

We can override these sounds by introducing the ``uiAudio`` object in our [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List). Every property in this object corresponds to a sound.

Currently the only audio sound we use is the tap sound.

```js
gameJSON = {
    ...
    "uiAudio": {
        "tap": "ui/mycustomtapsound.mp3"
    }
    ...
}

```