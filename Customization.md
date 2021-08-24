One of the biggests strengths of VNgine is that it allows you to customize every single element you can see in the screen.

There are some properties in the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List) that allow for basic customization. But if you really want to make the UI in your game look the way you want we recommend you check the ["Advanced" Customization with CSS](https://github.com/Jose134/VNgine/wiki/Customization#Advanced-Customization-with-CSS) section.

## VNgine's Logo

VNgine by default shows its logo on the menu screen. You can disable it using the ``enableVNgineLogo`` property of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

If you don't want to remove the logo, but it doesn't look great over your background, there are both light and dark versions available. You can choose one with the ``VNgineLogoVersion`` of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

![Logo Dark](https://github.com/Jose134/vngine/blob/main/img/Powered-by-VNgine-Dark-with-BG.png?raw=true)
![Logo Light](https://github.com/Jose134/vngine/blob/main/img/Powered-by-VNgine-Light-with-BG.png?raw=true)

> :warning: Please notice that dark and light refers to the text color, NOT to the background color.
> 

## Game's Title

In the menu screen your game's title will be displayed by default. The title is defined by the ``title`` property in the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

If you prefer to integrate the title of your game in the background image of the menu, you can disable the previous text by setting the ``displayTitle`` property of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List) to *false*.


## Backgrounds

You can assign a background image to every screen in VNgine using the following properties of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List).

- **menuBackground**
- **settingsBackground**
- **savefilesBackground**
- **backlogBackground**
- **galleryBackground**

As specified in the Game Object's page, the root directory for the images will be the *img/backgrounds* folder in the game's resources directory. Using the template structure from the [Quickstart](https://github.com/Jose134/vngine/wiki/Quickstart) page:

- Project root/
  - engine/
  - game/
    - res/
      - audio/  
      - img/
        - backgrounds/ <------ Inside this folder
        - cg/
        - characters/
    - game.json
  - index.html

## Color Palette

You can easily modify the colors of the UI from your [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List) using the ``uiColors`` property. Every key in this object corresponds to a variable of the engine's stylesheet, these variables are used through the whole CSS file to assign colors to the UI elements.

The following object would set all the possible colors to their  default values, use it as a reference of the different colors you can modify:

```js
"uiColors": {
    "main": "#7091FF",
    "main-darkened": "#577EFF",
    "main-hover": "#8AA5FF",
    "default-background": "#00061A",
    "input-text": "#E5EBFF",
    "input-text-focus": "#FFFFFF",
    "input-background": "#00061A",
    "input-background-focus": "#000C33",
    "input-range-slider": "#E5EBFF",
    "input-range-slider-hover": "#FFFFFF",
    "input-range-thumb-focus": "#E5EBFF",
    "btn-main": "#8AA5FF",
    "btn-main-darkened": "#7091FF",
    "btn-main-hover": "#A3B8FF",
    "border": "#3356CC",
    "border-hover": "#4767D1",
    "text": "#E5EBFF",
    "text-hover": "#FFFFFF",
    "dialog-box-text": "#FFFFFF",
    "dialog-box-character": "#00061A",
    "modal-background": "#00061A66", /* 40% opacity */
    "dialog-box-background": "#7091FFD9", /* ~85% opacity */
    "backlog-list-item-background": "#00061A66", /* 40% opacity */
    "backlog-list-item-background-hover": "#00061A99", /* 60% opacity */
    "backlog-list-item-text": "#E5EBFF",
    "page-text": "#CCD8FF",
    "page-text-hover": "#E5EBFF",
    "page-text-selected": "#FFFFFF",
    "option-text": "#A3B8FF",
    "option-text-hover": "#BDCCFF"
}
```

If you're not sure of what color you should modify to affect an specific element we recommend you use the Inspect Element option of your browser to check its style, the color will be inside a class starting with the prefix "*vngine-*".

![Inspect Element Demonstration](https://github.com/Jose134/vngine/blob/main/img/inspect-element.gif?raw=true)

## "Advanced" Customization with CSS

This is were things really start getting interesting. Since VNgine runs entirely on the browser, everything is made out of HTML elements, meaning that we can modify their look through CSS.

If you don't know any HTML or  CSS, don't worry, you can still follow this guide. These languages are easy for the most part and really well documented, so as long as you google the words you don't understand you should be fine.

The first option here would be to directly modify VNgine's included stylesheet, but I'd advise against it. Instead, we're going to create another stylesheet on top and either override VNgine's classes or use id selectors. This will allow us to easily restore the default look if we mess up.

We're going to start from the template we got by following the [Quickstart](https://github.com/Jose134/vngine/wiki/Quickstart) page.

First, we need to create a CSS file in our game folder called *customstyle.css*. Then, we're going to import it in the HTML file.

```html
<head>
    ...
    <link rel="stylesheet" href="engine/styles.css">
    <!-- IMPORTANT: Import your stylesheet AFTER the engine's -->
    <link rel="stylesheet" href="game/customstyle.css">
    ...
</head>
```

Now we'll open our custom stylesheet. Lets say we want to get rid of the button's border and rounded corners. For this we have to modify the ``vngine-btn`` class:

```css
/* Modify buttons */
.vngine-btn {
    border: none;      /* Removes the border */
    border-radius: 0;  /* Removes the corner curvature */
}
```

We should get the following result:

![CSS Tutorial 1](https://github.com/Jose134/vngine/blob/main/img/css-1.png?raw=true)

Next, we are going to make each button on the menu their own color. For this we will use id selectors.

```css
/* Modify buttons */
.vngine-btn {
    border: none;
    border-radius: 0;
}

/* Custom colors for each menu button */
#vngine-menu-newgame-btn {
    background-color: #8c50ee;
}

#vngine-menu-continue-btn {
    background-color: #db50ee;
}

#vngine-menu-settings-btn {
    background-color: #ee50a7;
}
```

This should be the result:

![CSS Tutorial 2](https://github.com/Jose134/vngine/blob/main/img/css-2.png?raw=true)

With this you can go as far as you want. You can completely change everything, or just adjust some small details, it's up to you and your css knowledge. Just for fun we'll play with the menu buttons a bit further.

```css
/* All Buttons */
.vngine-btn {
    border: none;
    border-radius: 0;
}

/* Menu Buttons */
#vngine-menu-newgame-btn {
    width: 80%;
    padding-left: 20px;
    background: linear-gradient(to right, #8c50ee00 0%, #8c50eeff 50%, #8c50ee00 100%);

    transition: font-size 100ms;
}
#vngine-menu-newgame-btn:hover {
    font-size: 40px;
}

#vngine-menu-continue-btn {
    width: 80%;
    padding-left: 20px;
    background: linear-gradient(to right, #db50ee00 0%, #db50eeff 50%, #db50ee00 100%);

    transition: font-size 100ms;
}
#vngine-menu-continue-btn:hover {
    font-size: 40px;
}

#vngine-menu-settings-btn {
    width: 80%;
    padding-left: 20px;
    background: linear-gradient(to right, #8c50ee00 0%, #ee50a7ff 50%, #ee50a700 100%);

    transition: font-size 100ms;
}
#vngine-menu-settings-btn:hover {
    font-size: 40px;
}
```

![CSS Tutorial 3](https://github.com/Jose134/vngine/blob/main/img/css-3.png?raw=true)

Okay, maybe that doesn't look as cool as I had thought, but in my defense I'll say I'm not a designer.

### TODO: Classes and elements' id reference

For now you'll have to rely on inspect element, sorry.