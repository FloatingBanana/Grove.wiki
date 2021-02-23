# Introduction
chainshaders.lua lets you use two or more shaders at once. Can also be used to apply shaders as post processing effect.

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
```

# Functions
#### chain.start(...)
> Start applying shaders.

`...` (shaders): Shaders to be applied.
***
#### chain.stop()
> Stop applying shaders and draw the results to screen or active canvas.
***
#### chain.append(...)
> Appends one or more shaders. These will aways be applied before the shaders passed to chain.start().

`...` (shaders): Shaders to be appended.
***
#### chain.removeAppended(...)
> Remove specified appended shaders.

`...` (shaders): Shaders to be removed.
***
#### chain.clearAppended()
> Remove all appended shaders.
***
#### chain.resize(width, height)
> Resize the effective area.

`width` (number): The width of the area. Defaults to love.graphics.getWidth().

`heigh` (number): The height of the area. Defaults to love.graphics.getHeight().
***
#### chain(width, height)
> Create another chain instance. All setters returns itself.

`width` (number): The width of the area. Defaults to love.graphics.getWidth().

`heigh` (number): The height of the area. Defaults to love.graphics.getHeight().