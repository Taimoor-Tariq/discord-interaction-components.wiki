The examples below work if you have an interaction endpoint setup on you [application dashboard](https://discord.com/developers/applications).

![image](https://user-images.githubusercontent.com/45585081/158492106-147df697-abb5-4c45-9f13-9179a50b4136.png)

### Responding with a modal:
```js
// Create a modal
let modal = new Modal({ title: "Modal Title", custom_id: "modal_1" })
    .addShortInput({ label: 'Short Input', custom_id: 'short_input_1' })
    .addLongInput({ label: 'Long Input', custom_id: 'long_input_1' })

res.send({
    type: 9, // MODAL_RESPONSE
    data: modal // The modal we created
});
```

### Responding with message components:
```js
// Create a button group
let buttons = new ButtonGroup()
    .addButton({ label: 'Button 1', custom_id: 'button_1', style: 'Primary' })
    .addButton({ label: 'Button 2', custom_id: 'button_2', style: 'Secondary' });

// Create a select menu
let selectMenu =new SelectMenu({ custom_id: 'select_menu_1' })
    .addOption({ label: 'Option 1', value: 'option_1' })
    .addOption({ label: 'Option 2', value: 'option_2' })
    .addOption({ label: 'Option 3', value: 'option_3' })


res.send({
    type: 4, // CHANNEL_MESSAGE_WITH_SOURCE
    content: "Message with button and select menu",
    components: [ selectMenu, buttons ] // Components we created
});
```