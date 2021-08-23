One of the biggests strengths of VNgine is that it allows you to customize every single element you can see in the screen.

There's some properties in the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List) that allow for some basic customization. But if you really want to make the UI in your game look the way you want we recommend you check the ["Advanced" Customization with CSS](https://github.com/Jose134/VNgine/wiki/Customization#"Advanced"-Customization-with-CSS) section.

## VNgine's Logo

VNgine by default shows its logo on the menu screen. You can disable it using the ``enableVNgineLogo`` property of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

If you don't want to remove the logo but it doesn't look great over your background. There are both light and a dark versions available. You can choose one with the ``VNgineLogoVersion`` of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

![Logo Dark](https://github.com/Jose134/vngine/blob/main/img/Powered-by-VNgine-Dark-with-BG.png?raw=true)
![Logo Light](https://github.com/Jose134/vngine/blob/main/img/Powered-by-VNgine-Light-with-BG.png?raw=true)

> :warning: Please notice that dark and light refers to the text color, NOT to the background color.



# TODO:

## Game's Title

> - **title : *String***
> - **displayTitle: *bool***


## Backgrounds

> - **menuBackground: *String***
> - **settingsBackground: *String***
> - **savefilesBackground: *String***
> - **backlogBackground: *String***
> - **galleryBackground: *String***


## Color Palette

--vngine-color-main: #7091FF;
--vngine-color-main-darkened: #577EFF;
--vngine-color-main-hover: #8AA5FF;

--vngine-color-default-background: #00061A;

--vngine-color-input-text: #E5EBFF;
--vngine-color-input-text-focus: #FFFFFF;
--vngine-color-input-background: #00061A;
--vngine-color-input-background-focus: #000C33;

--vngine-color-input-range-slider: #E5EBFF;
--vngine-color-input-range-slider-hover: #FFFFFF;
--vngine-color-input-range-thumb-focus: #E5EBFF;

--vngine-color-btn-main: #8AA5FF;
--vngine-color-btn-main-darkened: #7091FF;
--vngine-color-btn-main-hover: #A3B8FF;

--vngine-color-border: #3356CC;
--vngine-color-border-hover: #4767D1;

--vngine-color-text: #E5EBFF;
--vngine-color-text-hover: #FFFFFF;

--vngine-color-dialog-box-text: #FFFFFF;
--vngine-color-dialog-box-character: #00061A;

--vngine-color-modal-background: #00061A66; /* 40% opacity */

--vngine-color-dialog-box-background: #7091FFD9; /* ~85% opacity */

--vngine-color-backlog-list-item-background: #00061A66; /* 40% opacity */
--vngine-color-backlog-list-item-background-hover: #00061A99; /* 60% opacity */
--vngine-color-backlog-list-item-text: #E5EBFF;

--vngine-color-page-text: #CCD8FF;
--vngine-color-page-text-hover: #E5EBFF;
--vngine-color-page-text-selected: #FFFFFF;

--vngine-color-option-text: #A3B8FF;
--vngine-color-option-text-hover: #BDCCFF;

## "Advanced" Customization with CSS

Basically add a stylesheet

### Elements' id reference