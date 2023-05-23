Tabs are bread to your Mint Mousse console sandwich. Without them; you can't display any components. They're also useful at keeping data organised in groups. 
# Fields
## Name [String]
This is the name of your tab that will show up in the navbar that users can click on.
## Components [Table]
This is an array of components that are held within your tab. See __Components__ for more details. It is important to note that there are no checks for circular dependency, and it will cause loops; so avoid that as there is no reason to loop components. 
## Active [Boolean]
This is the default active tab when the page is first opened. By default this would be your first tab. So you don't explicitly need to set it unless you wanted to start on a different tab.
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