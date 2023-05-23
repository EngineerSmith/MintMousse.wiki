Setting a custom icon for your webpage to display in the tab. 
# How to
As of writing, we only support `*.svg` icons. You can supply a `*.svg` file, or use our functions/tables to create your own custom icon.
```lua
local website = {
  -- Simple, just show an emoji
  icon = "🦆", 
  -- Advance, add a shape behind the emoji
  icon = { 
    emoji = "🦆",
    shape = "rect",
    color = "hotpink", -- sets both inside and outside colors if they have no value
    outsideColor = "crimson",
    insideColor = "orangered",
  },
  -- or supply a file with your svg
  icon = "file.svg",
}
```
# Fields
## Icon [String]
This can be an emoji or a file name pointing to an svg file.
```lua
local icon = "🍕"
local icon = "icon.svg"
```
## Icon [Table]
Within the table you can set a few attributes to generate your unique icon.
### emoji [String]
This will be the emoji shown above the shape
```lua
local icon = { 
  emoji = "🚀"
}
```
### Shape [String]
This will be the shape behind the emoji; this can be "rect", or "circle".
```lua
local icon = { 
  shape = "rect",
--shape = "circle",
}
```
### Rounded [Boolean]
This will add rounded corners to the rect shape so it isn't as brutel with it's sharp corners.
```lua
local icon = { 
  rounded = true
}
```
### Color [String]
This will define the color of the shape. You can use traditional hex colors `#00FF70`. You can go to the [following link](https://www.w3.org/TR/SVG11/types.html#ColorKeywords) which defines all the color keywords that can be used. You can also check [this file](https://github.com/EngineerSmith/MintMousse/blob/main/svg.lua).
```lua
local icon = { 
  color = "mintcream",
--color = "#00FF70",
}
```
### InsideColor / OutsideColor [String]
InsideColor defines the color used within the shape; whilst outsideColor defines the color used for the outline of the shape. You can use a hex color, or a color keyword as outlined by the `Color` field
```lua
local icon = { 
  insideColor = "red",
  outsideColor= "#00FF70",
}
```
### EasterEgg [Boolean]
Super secret Easter Egg that only works in FireFox because Chrome and Edge doesn't support it.
```lua
local icon = { 
  easterEgg = true,
}
```
##
# Example
```lua
local website = {
  icon = "🚁",
  -- or
  icon = "file.svg",
  -- or
  icon = {
    emoji = "🚀",
    shape = "circle",
    insideColor = "lime",
    outsideColor = "limegreen"
  }
}
```