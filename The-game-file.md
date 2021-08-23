The game.json file is a javascript file containing single variable which must be named gameJSON. This variable holds the Game Object, this contains all the data that will be used during the execution of the visual novel.

## Game Object Properties List

> - **title : *String*** \
  Defines the title of the visual novel 

> - **displayTitle: *bool*** \
  If set to true, the game title will be rendered in the menu screen.

> - **author: *String*** \
  Defines the author of the visual novel. \
  NOTE: Currently this doesn't have any use within the engine.

> - **enableVNgineLogo: *bool*** \
  If set to true, VNgine's logo will be displayed in the menu screen.
  NOTE: If undefined, it defaults to false.

> - **VNgineLogoVersion: *String*** \
  Can be set to either "light" or "dark". It defines the version of the logo displayed in the menu screen.
  NOTE: If undefined or the value is incorrect, it defaults to "light".

> - **menuBackground: *String*** \
  Filename for the background used in the menu screen. \
  NOTE: This file must be located inside the img/backgrounds folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "screenBackgrounds/menu.png" 
  
> - **settingsBackground: *String*** \
  Filename for the background used in the settings screen. \
  NOTE: This file must be located inside the img/backgrounds folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "screenBackgrounds/settings.png" 

> - **savefilesBackground: *String*** \
  Filename for the background used in the savefiles screen. \
  NOTE: This file must be located inside the img/backgrounds folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "screenBackgrounds/savefiles.png" 

> - **backlogBackground: *String*** \
  Filename for the background used in the backlog screen. \
  NOTE: This file must be located inside the img/backgrounds folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "screenBackgrounds/backlog.png" 

> - **galleryBackground: *String*** \
  Filename for the background used in the gallery screen. \
  NOTE: This file must be located inside the img/backgrounds folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "screenBackgrounds/gallery.png" 

> - **uiColors: *Object*** \
  Every property of this object will override one of the default colors for the UI. For more information check the Color Palette section of the [Customization](https://github.com/Jose134/vngine/wiki/Customization#Color-Palette) page of this wiki.

> - **uiAudio: *Object*** \
  Every property of this object will override one of the defaults sounds for the UI. For more information check the UI Sound effects section of the [Sound](https://github.com/Jose134/vngine/wiki/Sound) page of this wiki.

> - **menuMusic: *String*** \
  Defines the audio track to use as music in the menu screen. \
  Check the background music section of the [Sound](https://github.com/Jose134/vngine/wiki/Sound#Background-Music) page of this wiki for more information.

> - **customVariables: *Object*** \
  Every property of this object will be a user-defined variable that you can use in the game. For more information check the [Game-specific variables](https://github.com/Jose134/vngine/wiki/Game-specific-variables) page of this wiki. 

> - **characters: *\[Object\]*** \
  Array containing all the [Character Objects](https://github.com/Jose134/vngine/wiki/Character-Object) of the game.

> - **gallery: *\[String\]*** \
  Array containing the filenames for every CG art of the gallery. \
  NOTE: The files must be located inside the img/cg folder of the game's resources directory. \
  NOTE: You can place the image within subfolder of said directory and refer to it such as, for example, "firstChapterCG/cg1.png" \
  NOTE: If undefined or empty, the gallery button of the menu screen won't be rendered.

> - **nodes: *\[Object\]*** \
  Array of [Node Objects](https://github.com/Jose134/vngine/wiki/Node-Object), these will define the nodes of the visual novel.