## Widget containers :
- [Frame](Frame)
- [WidgetList](WidgetList)
- [LinkedWidget](LinkedWidget)


## Widgets :
- [Widget](Widget)
- [Rectangle](Rectangle)
- [Text](Text)
- [TextInput](TextInput)
- [Image](Image)

## Basic tips :

helloworld.lua
```lua
local yaowbgl = require('yaowbgl')

local root = yaowbgl.widget.Frame() --create the root frame to put widgets into
local label = yaowbgl.widget.Text(root,2,2,'hello world !',0xffffff) --white text on default background
root:draw() --draw everything
event.pull("key_down") -- wait for keypress to keep things on screen

```