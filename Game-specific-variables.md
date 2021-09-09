VNgine offers the option to use custom variables in your game. These can be used to make your game more dynamic and allows for creating more personalized experiences for the player. In our demo game variables are used for letting the player choose the name of some characters and also as flags that let us modify trigger different variables depending on what the player does. Learning how to use these is really important if you want to make the world react to the player's interactions.

## Creating a custom variable

To create a variable we need to add a new property to the ``customVariables`` property of the [Game Object](https://github.com/Jose134/VNgine/wiki/The-game-file#Game-Object-Properties-List). If the property doesn't exist, create it.

Every property in the ``customVariables`` object will be a variable we can access. This is an example from our demo game:

```js
gameJSON = {
    ...
    "customVariables": {
        "mcname": "MC",
        "mcnameattempts": 0,
        "mcnamekun": "{mcname}-kun",
        "guidechanname": "Guide-chan",
        "audiochanvisits": 0,
        "hensuuvisits": 0,
        "calledguidechancute": 0
    },
    ...
}
```

There are two types of variables currently supported in VNgine: 
- Numerical variables: They store a number, either integer or real with the decimal separator notated by a dot ``.``
- Text variables: Also known as strings. They store text.

Booleans are not currently supported, in our demo we use numerical values with 0 being false and positive numbers being true to achieve this functionality.

The name of our variable will the same as the name of the property we add. In our previous example, the first variable's name would be *mcname*. The value that we assign here to the variables will be their **initial value**. If you don't have any starting value for your variables we recommend using 0 for numerical variables and "" (empty string) for text variables rather than *undefined* or *null*.

## Reading custom variables

To get the value of a variables we write its name inside curly brackets.

VNgine will check for variables in the following places:
- Variable values.
- [Dialog Object](https://github.com/Jose134/VNgine/wiki/Dialog-Object#dialog-object-properties-list)'s text property.
- [Decision Object](https://github.com/Jose134/VNgine/wiki/Decision-Object#decision-object-properties-list)'s text property.
- [Character Object](https://github.com/Jose134/VNgine/wiki/Character-Object#Character-Object-Properties-List)'s name property.
- [Input Object](https://github.com/Jose134/VNgine/wiki/Input-Object#input-object-properties-list)'s message property.
- Expressions (explained in the next section).

You can also access a character's name using the following notation:
``{characterX.name}`` where X is the index of the character.

### Examples

Here's an example of how to read variables from our demo game:

```js
...
dialog: [
    ...
    {
        "changeCharacterPicture": [
            { "character": 4, "picture": 0 }
        ],
        "character": 2,
        "text": "Hello {character4.name}-kun, this is {mcname}, he wants to learn about variables. Can you help him out?" // <--- This line
    },
    ...
]
...
```

Now lets suppose the following: We want to have a character called with a different honorific depending on what character is speaking. We can achieve this using variables like this.

```js
gameJSON = {
    ...
    //First we create our characters
    "characters": [
        {
            "name": "Main Character",
            "pictures: [...]
        },
        {
            "name": "1",
            "pictures": [...]
        },
        {
            "name": "2",
            "pictures": [...]
        }
    ],
    ...
    // Next we create variables to store how 1 and 2 will call Main Character
    "customVariables": {
        "char1_way_of_calling_char0": "{character0.name}-kun",
        "char2_way_of_calling_char0": "{character0.name}-san"
    },
    ...
    "nodes": [
        ...
        {
            //Finally, we read the values of these variables in the game
            "dialog": [
                {
                    "character": 1
                    "text": "{char1_way_of_calling_char0}, you are the best!"
                },
                {
                    "character": 2,
                    "text": "Yeah! {char2_way_of_calling_char0}, you are awesome!"
                }
            ]
        },
        ...
    ]
}
```
The advantage of doing this over manually writing the name the way we want is that if we now decide that it'd be better for 2 to call Main Character in a different way we can just modify the value of the variable and the change will be updated in the whole game.

## Modifying custom variables

The last thing we need to make complete use of variables is being able to modify their value in-game.

The first way we can modify a value is assigning player's input to it. To do this we need to create an [Input Node](https://github.com/Jose134/vngine/wiki/Input-Object). This will display a dialog box where the user can input text and it will be saved into the specified variable.

Please remember that this only works for text variables. Even if the user inputs a number, it will be stored as a string (for example, 0 will be saved as "0" making it a text that says 0 instead of an actual number).

The second way we can modify a variable is through the ``setVariable`` property of a [Decision Object](https://github.com/Jose134/VNgine/wiki/Decision-Object#decision-object-properties-list). This is an object that receives a variable name and an expression. The given expression gets evaluated by VNgine's MathParser and the result gets stored into the variable.

The parser currently supports the following operators:
- Parenthesis ``( )``
- Arithmetic
  - Exponentiation ``^``
  - Multiplication ``*``
  - Division ``/``
  - Addition ``+``
  - Substraction ``-``
- Logical
  - Greater than ``>``
  - Greater or equal ``>=``
  - Less than ``<``
  - Less or equal ``<=``
  - Equal ``==``

>:warning: personal programmer rant about why this was done this way. \
> I am aware that this parser is very limiting and very likely to fail and produce all sort of bugs but this was done for security reasons. The initial approach was to use JavaScript's ``eval`` function but this could lead to malicious input running. I know this probably won't ever really be a problem since all the data is stored in localStorage and it only ever gets displayed for the user that wrote the input in the first place buuuuuuut, you know how this goes. Security first, eval bad, custom regex-based parser "good". I hope to improve it heavily in future updates but for now it is what it is.

### Examples

Giving the player the option to choose their name:

```js
gameJSON = {
    ...
    "characters": [
        {
            "name": "{MCName}", // <--- We set our main character's name to read our variable
            "pictures: [...]
        }
    ],
    ...
    "customVariables": {
        "MCName": "..." // <--- We create the variable
    },
    ...
    "nodes": [
        ...
        { //We ask the user to input their name
            "input": {
                "message": "What's your name?",
                "variable": "MCName"
            },
            "nextNode": 3
        },
        ...
    ]
}
```

Rising a flag:

```js
nodes: [
    ...
    {
        "decision": [
            {
                "text": "Yes, I agree.",
                "targetNode": 26
            },
            {
                "text": "I don't know, {guidechanname} seems cuter to me.",
                "setVariable":
                {
                    "variable": "calledguidechancute",
                    "expression": "1" // <--- Set the flag to 1
                },
                "targetNode": 27
            },
            {
                "text": "She isn't that beautiful.",
                "targetNode": 27
            }
        ]
    },
    ...
    {
        "logicBranch": [
            {
                "expression": "{calledguidechancute} == 1", // <--- Check if the flag was risen
                "targetNode": 34
            }
        ],
        "nextNode": 35 // <--- Skips the custom dialog if the flag's value isn't 1
    },
    {
        "dialog": [ // <--- This dialog will play if the flag was risen
            {
                "changeCharacterPicture": [
                    { "character": 2, "picture": 5 }
                ],
                "character": 2,
                "text": "By the way... I've heard you think there's someone who's kinda cute..."
            },
            {
                "character": 1,
                "text": "Were you listening?!"
            },
            {
                "changeCharacterPicture": [
                    { "character": 2, "picture": 1 }
                ],
                "character": 2,
                "text": "Maybe I was, or maybe I looked up a variable for it... Who knows? hahaha."
            }
        ],
        "nextNode": 35
    },
    ...
]
```