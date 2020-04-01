# Introduction
draworder.lua allows you to call functions (usually love.graphics functions) in a specified order.

# Example
```lua
local order = require "grove.draworder"

local image = nil

function love.load()
    image = love.graphics.newImage("image.png")
end

function love.draw()
    order.queque(3, "setColor", 1, 0, 0, 1)
    order.queque(1, "setColor", 0, 1, .5, 1)
    order.queque(4, "circle", 100, 100, 50, 100)
    order.queque(2, "rectangle", 50, 50, 100, 100)
    order.queque(-7, "draw", image, 130, 25)

    order.present()
    --Here will be called all quequed functions in the following order:
    --love.graphics.draw(image, 130, 25)
    --love.graphics.setColor(0, 1, .5, 1)
    --love.graphics.rectangle(50, 50, 100, 100)
    --love.graphics.setColor(1, 0, 0, 1)
    --love.graphics.circle(100, 100, 50, 100)
end
```

# Functions

### order.queque(order, function, ...)

`order` (number): 