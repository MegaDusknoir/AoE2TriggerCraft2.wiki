# Trigger Craft II Manual

The English manual covers only essential instructions; refer to the Chinese version for detailed operational instructions.

### Saving

Use the menu option `File -> Save As...` or the shortcut `Ctrl+Shift+S` to save the scenario.

#### Why can't I save directly?

AoE2ScenarioParser does not recommend overwriting the original scenario, and Trigger Craft follows this same practice.

The `Save` option and the `Ctrl+S` shortcut are disabled by default. If you still wish to use this feature, you can enable it by checking `Enable Overwriting Source Scenario` under `Edit -> Preferences...`.

### Mapping Editor

This tab is used to define "mappings" for unit, tile, area. When duplicating a trigger for multiplayer, if the unit, tile, area matches an entry in a mapping, the corresponding attribute for duplicated trigger will be modified according to the value defined in the mapping, much like how operations on "player" attribute.

Defined mappings are not saved within the scenario, use the `Load...` and `Save...` to save or retrieve them manually.

### Localized Effect

You can now define localized message effect, allowing players using different languages ​​to see content in their languages ​​within the same match.

For instance, select the new "Send Chat (Localized)" effect type from the list. Just like the standard "Send Chat" effect, you can configure the "Source Player" attribute. And in the "Message", you shall provide a JSON-formatted string, following the example below:

```json
{
    "group": {
        "zh": [13, 15]
    },
    "default": "Hello",
    "7": "にゃんぱすー",
    "zh": "你好"
}
```

`default` defines the default message, `7` is the Locale ID for Japanese (refer to [Constants - AoE2DE UGC Guide](https://ugc.aoe2.rocks/general/xs/constants/constants/#24-locale)), and `zh` is a customizable language group—in this example, we use the same message for both Simplified Chinese and Traditional Chinese.

Please check the effect abstract in the trigger treeview; if the displayed message content is empty, it indicates that the entered JSON text is invalid.