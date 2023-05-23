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
## Icon [Table]
Within the table you can set a few attributes to generate your unique icon.
### emoji [String]
This will be the emoji shown above the shape
### Shape [String]
This will be the shape behind the emoji; this can be "rect", or "circle".
### Round [Boolean]
This will add rounded corners to the rect shape so it isn't as brutel with it's sharp corners. 
### Color [String]
This will define the color of the shape. You can use this image, or go to the [following link](https://www.w3.org/TR/SVG11/types.html#ColorKeywords) which defines all the color keywords that can be used.
![svg color swatch](https://upload.wikimedia.org/wikipedia/commons/e/e7/SVG1.1_Color_Swatch.svg)
### InsideColor / OutsideColor [String]
InsideColor defines the color used within the shape; whilst outsideColor defines the color used for the outline of the shape.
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