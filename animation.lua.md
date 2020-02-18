# Introduction
> Simple animation library. Supports sprite sheets and image sequences.

# Example
```lua
animation = require "grove.animation"

local sheet = nil
local sequence = nil

function love.load()
    --Sprite sheet animation
    local spritesheet = love.graphics.newImage("sheet.png")
    sheet = animation.newSheet(spritesheet, 10, 32, 32, 1, 5)

    --Image sequence animation
    local imageList = {}
    for i = 1, 20 do
        imageList[i] = love.graphics.newImage("images/image"..i..".png")
    end
    sequence = animation.newSequence(imageList, 20, 20)

    --Play animations
    sheet:setLoop(true):play() --You can chain functions
    sequence:play()
end

function love.draw()
    sheet:draw(100, 100, 3, 3)
    sequence:draw(300, 100, 1, 1, math.pi)
end

function love.update(dt)
    sheet:update(dt)
    sequence:update(dt)
end
```