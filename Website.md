This is the table that contains all information used to create your console. You can check out the Builder to have an easier time creating your console.
# Fields
## Title [String]
This is the string that will name the tab of the webpage; and the name shown in the top left corner of the navbar.
## Icon [String/Table]
This is the web icon you can view at the top of the webpage. As of writing, only svg is supported. You can go to the Icon page to understand more.
## Tabs [Table]
This is the table that contains all tabs that are displayed on the webpage. You can go to the Tabs page to understand more.
# Example
```lua
local website = {
  title = "MintMousse",
  icon = "🛸",
  tabs = { ... },
}
```