You can use the returned controller to update and change information that is displayed on the webpage. The controller will error if you try to change an index you are not allowed to change.
# Functions
## getByID(id: String)
This will return the component which id matches the id you have given.
# Fields
You can access all the fields of the given `website` table, but you can only edit values that can be updated on the webpage. If you update a value in this table it will either error, or push the update to the webserver thread for it to update the webpage.

Indeed this can cause some ill looking code.
```lua
controller.tabs[1].components[1].children.percentage = 50

-- or
local progressBar = controller.tabs[1].components[1].children
progressBar.percentage = 50
```

There are functions to help with this issue; however, you will need to set custom `id` or find the id that has been set on the component.