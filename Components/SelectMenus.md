You can respond to an interaction with a message with `SelectMenu`.

## Creating a Select Menu:

You can create a `SelectMenu` by typing `new SelectMenu()`. 

### Example
```js
const { SelectMenu } = require('discord-interaction-components');

// Create a new SelectMenu with no options
let s = new SelectMenu({
    custom_id: 'select_menu_1'
});
```
Result:
```json
{
    "type": 1,
    "components": [
        {
            "type": 3,
            "custom_id": "select_menu_1",
            "options": []
        }
    ]
}
```

## Adding Options:



### Example:
```js
const { SelectMenu } = require('discord-interaction-components');

// Create a new SelectMenu with no options
let s = new SelectMenu({
    custom_id: 'select_menu_1'
});

// Add an option to the SelectMenu
s.addOption({
    label: 'Option 1',
    value: 'option_1'
});
```
Result:
```json
{
    "type": 1,
    "components": [
        {
            "type": 3,
            "custom_id": "select_menu_1",
            "options": [
                {
                    "label": "Option 1",
                    "value": "option_1"
                }
            ]
        }
    ]
}
```

### You can add multiple options to the select menu in a single call:
```js
const { SelectMenu } = require('discord-interaction-components');

let s = new SelectMenu({
            custom_id: 'select_menu_1'
        })
        .addOption({
            label: 'Option 1',
            value: 'option_1'
        })
        .addOption({
            label: 'Option 2',
            value: 'option_2'
        })
        .addOption({
            label: 'Option 3',
            value: 'option_3'
        });
```
Result:
```json
{
    "type": 1,
    "components": [
        {
            "type": 3,
            "custom_id": "select_menu_1",
            "options": [
                {
                    "label": "Option 1",
                    "value": "option_1"
                },
                {
                    "label": "Option 2",
                    "value": "option_2"
                },
                {
                    "label": "Option 3",
                    "value": "option_3"
                }
            ]
        }
    ]
}
```