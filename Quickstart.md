If you only want the template code, create the project structure as shown right below and copy paste the last two code snippets into index.html and game.json respectively. But if you want to know what they do read through this whole page, please :')

First of all we're going to need to download vngine from the [releases](https://github.com/Jose134/VNgine/releases) page and place it inside our project folder.

For this example will be using the following structure, but you can indicate vngine the path to both the game and the engine resources folders as we'll discuss later.

- Project root/
  - engine/  <--- Downloaded from releases
  - game/
    - res/
      - audio/
      - img/
        - backgrounds/
        - cg/
        - characters/
    - game.json
  - index.html

Please notice that the name of the folders inside the res directory is important and should not be changed. This would result in VNgine not being able to find the resources of your game.

Now we are going to set up the index.html file. We'll start from a basic HTML template (if you're using VSCode type ! and hit enter to generate it).


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My awesome VN</title>
</head>
<body>
    
</body>
</html>
```

Next wer're going to import VNgine's stylesheet and script, along with our game.json file

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My awesome VN</title>

    <link rel="stylesheet" href="engine/styles.css">
</head>
<body>
    
    <script src="game/game.json"></script>
    <script src="engine/vngine.js"></script>
</body>
</html>
```

By default VNgine will search for the resources folders in "./engine/res/" and "./game/resources/". We can modify these locations by adding the data-game-res-dir and data-engine-res-dir attributes to the script. We can see this being used in the [demo's html file](https://github.com/Jose134/VNgine/blob/main/demo/demo.html).

```html
<script src="../engine/vngine.js" data-game-res-dir="res" data-engine-res-dir="../engine/res"></script>
```

We need to provide VNgine with a div where it will place all the generated HTML, it must have the id "vngine-div" for VNgine to find it. The game will adapt to this div so we're in charge of making it the right size and placing it properly. VNgine only modifies the div's size to make it fullscreen.

Let's create it in our HTML file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My awesome VN</title>

    <link rel="stylesheet" href="engine/styles.css">
</head>
<body>
    <div id="vngine-div" style="top: 10px; width: 1600px; height: 900px;"></div>
    
    <script src="game/game.json"></script>
    <script src="engine/vngine.js"></script>
</body>
</html>
```

Now everything should be working properly. As a final step we can optionally import the fonts VNgine uses by default. If you plan on changing it later on you can skip this step.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My awesome VN</title>

    <link rel="stylesheet" href="engine/styles.css">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap" rel="stylesheet">
</head>
<body>
    <div id="vngine-div" style="top: 10px; width: 1600px; height: 900px;"></div>
    
    <script src="game/game.json"></script>
    <script src="engine/vngine.js"></script>
</body>
</html>
```

Now we have everything set up but we're missing our game, VNgine won't play any visual novel if there's no visual novel, right?

Everything will be done inside the game.json file. This is actually a js file containing a single variable which must be named gameJSON. This variable is an object where all the information lives.

```js
gameJSON = {
    "title": "My awesome VN",
    "displayTitle": true,
    "author": "Your name in here",
    "enableVNgineLogo": true,
    "VNgineLogoVersion": "light",
    "characters": [
        {
            "name": "DarkBird",
            "pictures": []
        }
    ],
    "nodes": [
        {
            "setBackground": null,
            "setCharacters": null,
            "dialog": [
                {
                    "character": 0,
                    "text": "Welcome to VNgine!"
                }
            ],
            "nextNode": null
        }
    ]
}
```

With this you have got everything you need to start making your game. Check [The game file](https://github.com/Jose134/vngine/wiki/The-game-file) page for documentation on everything you can do in your game. Good luck and have fun!