# Introduction
draworder.lua allows you to call functions (usually love.graphics functions) in a specified order.

# Example
```lua
local order = require "grove.draworder"

local image = nil

local function drawImage(x, y)
    love.graphics.setBlendMode("subtract")
    love.graphics.draw(image, x, y)
    love.graphics.setBlendMode("alpha")
end

function love.load()
    image = love.graphics.newImage("image.png")
end

function love.draw()
    order.queque(3, "setColor", 1, 0, 0, 1)
    order.queque(1, "setColor", 0, 1, .5, 1)
    order.queque(4, "circle", 100, 100, 50, 100)
    order.queque(2, "rectangle", 50, 50, 100, 100)
    order.queque(-7, drawImage, 130, 25)

    order.present()
    --Here will be called all quequed functions in the following order:
    --drawImage(130, 25)
    --love.graphics.setColor(0, 1, .5, 1)
    --love.graphics.rectangle(50, 50, 100, 100)
    --love.graphics.setColor(1, 0, 0, 1)
    --love.graphics.circle(100, 100, 50, 100)
end
```

# Functions

### order.queque(order, func, ...)
> Adds a function to the queque stack.

`order` (number): The position in the stack. Accepts any number, even math.huge.

`func` (string or function): The function to be executed. If you give a string then love.graphics[func] will be called.

`...` (mixed): The arguments to be passed to `func`.
***
### order.present(sort)
> Executes all quequed functions in the defined order and clears the stack.

`sort` (function): A custom sorting function. If omited, a default one will be used

Function signature:
```lua
local function sort(a, b)
    local a_order, b_order = a.order, b.order --The order you passed in the order.queque
    local a_stack, b_stack = a.stack, b.stack --The order that function was quequed

    --write your sorting function here
end
```
***
### order.clearQueque()
> Clears all quequed functions
***
### order.clearCache()
> Clears all cached tables.

Note: draworder.lua stores all quequed functions and arguments in tables. These tables are created when calling `order.queque`. To avoid creating a lot of tables in every update, some tables are cached to be reused later.