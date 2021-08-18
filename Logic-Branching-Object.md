Logic Branching nodes are special because they are the only ones that don't wait for any kind of user input. They are used to branch the story using custom logic. Logic Branching objects define the logic to evaluate and the node that should be loaded if the condition checks to true.

## Logic Branching Object Properties List

> - **expression: *String*** \
    Expression to evaluate.

> - **targetNode: *number*** \
    Index of the node to load if the given expression evaluates to true.

## Example

```js
nodes: [
    ...
    {
        "logicBranch": [
            {
                "expression": "{affection} > 20",
                "targetNode": 40
            },
            {
                "expression": "{affection} > 10",
                "targetNode": 20
            }
        ],
        "nextNode": 80
    },
    ...
]
```

If the affection variable is greater than 20, we will jump to node with index 40. Otherwise the next Logic Branching Object will be evaluated, in which we jump to node index 20 if the affection variable is greater than 10. Finally, if none of the conditions are met, we jump to node index 80.

This could be translated to an if-statement in any programming language.
```js
if (affection > 20) {
    loadNode(40);
}
else if (affection > 10) {
    loadNode(20);
}
else {
    loadNode(80);
}
```