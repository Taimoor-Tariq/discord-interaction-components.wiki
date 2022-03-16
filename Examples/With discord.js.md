`Modals` are not supported by [discord.js v13](https://discord.js.org/) yet.

### Responding with a modal:
```js
// Not supported by discord.js v13 or below
// Wait for discord.js v14 to be released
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
    .addOption({ label: 'Option 3', value: 'option_3' });

client.on('interactionCreate', async interaction => {
	if (!interaction.isCommand()) return;

    await interaction.reply({
        type: 4, // CHANNEL_MESSAGE_WITH_SOURCE
        content: "Message with button and select menu",
        components: [ selectMenu, buttons ] // Components we created
    });
});
```