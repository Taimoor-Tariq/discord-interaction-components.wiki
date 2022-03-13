# Modal

You can respond to an interaction with a `Modal` with text inputs.

## Creating a modal:

You can create `Modal` by typing `new Modal()`. This takes 2 parameters:
- `title`: The title of the modal.
- `custom_id`: The custom id of the modal.

### Example
```js
const { Modal } = require('discord-interaction-components');

// Create a new modal with no components
let m = new Modal('Modal Title', 'modal_1');

console.log(m);
// {
//     title: 'Modal Title',
//     custom_id: 'modal_1',
//     components: []
// }
```

## Adding Components:

A `Modal` can only have `TextInputs` for now. Discord has provided us with 2 types of `TextInput`s:
- `ShortInput`: A text input that fits in a single line in the modal.
- `LongInput`: A text input that fits in multiple lines in the modal.

You can add a `TextInput` by using the `addShortInput` or `addLongInput` methods.

### Example
```js
const { Modal } = require('discord-interaction-components');

// Create a new modal with no components
let m = new Modal('Modal Title', 'modal_1');

m.addShortInput({
    label: 'Short Input',
    custom_id: 'short_input_1'
});

console.log(m);
// {
//     "title": "Modal Title",
//     "custom_id": "modal_1",
//     "components": [
//         {
//             "type": 1,
//             "components": [
//                 {
//                     "type": 4,
//                     "label": "Short Input",
//                     "style": 1,
//                     "custom_id": "short_input_1"
//                 }
//             ]
//         }
//     ]
// }
```