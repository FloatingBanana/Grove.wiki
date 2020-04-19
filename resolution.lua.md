# Introduction
resolution.lua helps you to easily handle your game's resolution. It also handles love.mouse and love.touch events.

# Example
```lua
local resolution = require "grove.resolution"

local config = {
    width = 640,
    height = 480,
    aspectRatio = true,
    centered = true,
    clampMouse = true,
    clip = true,
    replace = {}
}

function love.load()
    resolution.init(config)
end
```