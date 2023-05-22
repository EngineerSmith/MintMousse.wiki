Tabs are bread to your Mint Mousse console sandwich. Without them; you can't display any components. They're also useful at keeping data organised in groups. 
# Fields
## Name [String]
This is the name of your tab that will show up in the navbar that users can click on.
## Components [Table]
This is an array of components that are held within your tab. See __Components__ for more details.
## Active [Boolean]
This is the default active tab, by default this would be your first tab.
# Example
```lua
local website = {
  title = "Example website"
  tabs = {
    {
      name = "Dashboard",
      active = true,
      components = { ... }
    }, {
      name = "Logs",
      components = { ... }
    }
  }
}
```