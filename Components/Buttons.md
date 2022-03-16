You can respond to an interaction with a message with `Buttons`.

## Creating a Button Group:
You can create a `ButtonGroup` by typing `new ButtonGroup()`.

You can add buttons to the group by calling `addButton()`. `Buttons` can be created with the following parameters:
- `label`: The label of the button.
- `custom_id`: The custom id of the button. - *(default: `null`, required if no `url` provided)*
- `style`: The style of the button. - *(default: `Primary`)*
- `disabled`: Whether the button is disabled. - *(default: `false`)*
- `emoji`: The emoji of the button. - *(default: `null`)*
- `url`: The url of the button. - *(default: `null`, required if no `custom_id` is provided)*

### Example
```js
const { ButtonGroup } = require('discord-interaction-components');

// Create a new ButtonGroup with no buttons
let b = new ButtonGroup()

// Add a button to the ButtonGroup
b.addButton({
    label: 'Button 1',
    custom_id: 'button_1',
    style: 'Primary'
});
```
Result:
```json
{
    "type": 1,
    "components": [
        {
            "type": 2,
            "style": 1,
            "label": "Button 1",
            "custom_id": "button_1"
        }
    ]
}
```

### You can add multiple buttons to the group in a single call:
```js
const { ButtonGroup } = require('discord-interaction-components');

// Create a new modal with no components
let b = new ButtonGroup()
        .addButton({
            label: 'Button 1',
            custom_id: 'button_1',
            style: 'Primary'
        })
        .addButton({
            label: 'Button 2',
            custom_id: 'button_1',
            style: 'Secondary'
        });

```
Result:
```json
{
    "type": 1,
    "components": [
        {
            "type": 2,
            "style": 1,
            "label": "Button 1",
            "custom_id": "button_1"
        },
        {
            "type": 2,
            "style": 2,
            "label": "Button 2",
            "custom_id": "button_1"
        }
    ]
}
```