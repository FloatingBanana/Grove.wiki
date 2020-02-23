# Introduction
chainshaders.lua lets you use two or more shaders at once.

# Example
```lua
chain = require "grove.chainshaders"

image = nil

--Shaders
ctr = love.graphics.newShader("shaders/ctr.shader")
dessaturate = love.graphics.newShader("shaders/dessaturate.shader")
boxblur = love.graphics.newShader("shaders/boxblur.shader")
filmgrain = love.graphics.newShader("shaders/filmgrain.shader")

function love.load()
    chain.resize(love.graphics.getDimensions())
    chain.append(crt)

    --Creating other instances
    otherChain = chain.new(love.graphics.getDimensions())

    image = love.graphics.newImage("image.png")
end

function love.draw()
    chain.start(dessaturate)
    love.graphics.setColor(1,0,0)
    love.graphics.circle("fill", 100, 100, 50, 5) -- Draws a pentagon

    --Nested chain
    otherChain:start(boxblur, filmgrain)
    love.graphics.setColor(1,1,1)
    love.graphics.draw(image, 200, 100)
    otherChain:stop()

    chain.stop()
end