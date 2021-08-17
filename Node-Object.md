Node objects hold the information of every node in the visual novel. Nodes define the different "scenes" of the game, containing the background image, characters, etc.

There are four different types of nodes:
- Dialog Node: if the node has the dialog property defined.
- Decision Node: if the node has the decision property defined.
- Input Node: if the node has the input property defined.
- Logic Branching Node: if the node has the logicBranch property defined.

:warning: Notice that defining different types for the same node is undefined behaviour. One type will take preference over the rest but since this is not a feature the order of preference might change in the future.


## Node Object Properties List

> - **setBackground: *String*** \
    Defines what background should be set when entering this node. \
    NOTE: If undefined, the background won't change, leaving the same as the previous node had. \
    NOTE: If set to null, the background image will be removed, leaving the background color of the div visible.

> - **setCharacters: *\[Object\]*** \
    Array of objects defining the character images to set. \
    These objects have the following properties: \
      - index: Index of the character. \
      - left: How far from the left should the image be offset (measured in %). \
      - right: How far from the right should the image be offset (measured in %). Will be overriden by the left property. \
      - picture: Index of the picture that will be displayed (from the [Character Object](https://github.com/Jose134/vngine/wiki/Character-Object)'s pictures array). If undefined it will default to 0. \
    NOTE: If undefined, the character images won't change, leaving the same as the previous node had. \
    NOTE: If set to null, the character images will be removed.

> - **unlockCG: *number*** \
    Index of the CG to unlock in the gallery screen.

> - **nextNode: *number*** \
    Index of the next node that should be loaded once this finishes executing. \
    NOTE: If set to null the game will end, returning to the menu screen.

> - **dialog: *\[Object\]*** \
    Array of [Dialog Objects](https://github.com/Jose134/vngine/wiki/Dialog-Object), if defined, this will make the node a Dialog Node, executing the dialog stored in this property.

> - **decision: *\[Object\]*** \
    Array of [Decision Objects](https://github.com/Jose134/vngine/wiki/Decision-Object), if defined, this will make the node a Decision Node, displaying a button for each object in this array so that the player can make the decision.

> - **input: *Object*** \
    Stores an [Input Object](https://github.com/Jose134/vngine/wiki/Input-Object), if defined, this will make the node an Input Node, rendering an input dialog so that the player's input is read.

> - **logicBranch: *\[Object\]*** \
    Array of [Logic Branching Objects](https://github.com/Jose134/vngine/wiki/Logic-Branching-Object), if defined, this will make the node a Logic Branching Node, evaluating the objects of this array in order until one of them evaluates to true. \
    NOTE: If none of the objects evaluates to true, it will use the nextNode property as a default and jump to it.