Decision objects store the information needed to execute a decision node. When one of these nodes is reached the user will be given a group of buttons to decide what path they want to take, every button corresponds to a decision object.

## Decision Object Properties List

> - **text: *String*** \
    Text to display on the button.

> - **targetNode: *number*** \
    Index of the node to load if this option is chosen.

> - **setVariable: *Object*** \
    Object that defines how a custom variable should be modified when this option is chosen. This object has the following properties: \
    - variable: Name of the variable. \
    - expression: Expression that will be evaluated, the resulting value is what will be assigned to the variable. \
    NOTE: For more information on how to use this property check the [Game-specific variables](https://github.com/Jose134/vngine/wiki/Game-specific-variables) page.