Dialog objects store the information needed to execute one part of the dialog. Every time the user clicks the next Dialog Object will be executed.

## Decision Object Properties List

> - **autosave: *bool*** \
    If set to true, will save the game on the Autosave savefile.

> - **character: *number*** \
    Index of the character speaking, the name of the character will be displayed in the Dialog Box.

> - **text: *String*** \
    Text to display in the Dialog Box.

> - **playEffect: *String*** \
    Specifies the filename of an audio file to play as a sound effect. \
    NOTE: This file must be located inside the audio folder of the game's resources directory. \
    NOTE: You can place the file within subfolder of said directory and refer to it such as, for example, "effects/explosion.mp3"

> - **playMusic: *String (filename inside audio folder in res)*** \
    Specifies the filename of an audio file to play as music. \
    NOTE: This file must be located inside the audio folder of the game's resources directory. \
    NOTE: You can place the file within subfolder of said directory and refer to it such as, for example, "music/action.mp3" \
    NOTE: Settings this property to an empty string will stop the currently playing music.

> - **changeCharacterPicture: *\[Object\]*** \
    Array of objects defining the new images for every character. \
    These objects have the following properties: \
      - character: Index of the character to modify. \
      - picture: Index of the picture that will be displayed (from the [Character Object](https://github.com/Jose134/vngine/wiki/Character-Object)'s pictures array).

> - **changeCharacterPosition: *\[Object\]*** \
    Array of objects defining the new positions for every character. \
    These objects have the following properties: \
      - character: Index of the character to modify. \
      - left: How far from the left should the image be offset (measured in %). \
      - right: How far from the right should the image be offset (measured in %). Will be overriden by the left property. \
      - time: Index of the picture that will be displayed (from the [Character Object](https://github.com/Jose134/vngine/wiki/Character-Object)'s pictures array). If undefined it will default to 0. \
      - type: String defining the CSS timing function of the transition. Check [this example](https://www.w3schools.com/css/tryit.asp?filename=trycss3_transition_speed) by W3Schools to see the available options in action.  