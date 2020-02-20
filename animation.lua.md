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

# Functions
## Constructors

#### animation.newSequence(sequence, speed, range)
> Create an animation using an image sequence.

`sequence` (table): A table containing a sequence of drawable objects.

`speed` (number): The speed of animation (in FPS). Defaults to 30.

`range` (number): The range of animation. Defaults to #sequence.
***
#### animation.newSheet(sheet, width, height, speed, range)
> Create an animation using a sprite sheet.

`sheet` (texture): A drawable object containing the sprite sheet to be animated.

`width` (number): The width of each sprite.

`height` (number): The height of each sprite.

`speed` (number): The speed of animation (in FPS). Defaults to 30.

`range` (number) : The range of animation. Defaults to imageWidth/width * imageHeight/height.

## General
These functions works for all animation types. All setters returns itself, so you can chain functions

***
#### object:update(dt)
> Updates the animation.

`dt` (number): Delta time.
***
#### object:play()
> Plays the animation. If animation has ended, then it will return to the first frame.
***
#### object:pause()
> Pauses the animation.
***
#### object:stop()
> Pauses the animation and return to the fist frame.
***
#### object:setLoop(state)
> Loops the animation.

`state` (boolean): True if animation can be looped, false otherwise.
***
#### object:setRewind(state)
> Rewind the animation

`state` (boolean): True to rewind animation, false to play normally.
***
#### object:setFrame(frame)
> Jumps animation to a specific frame.

`frame` (number): The frame to jump to.
***
#### object:setSpeed(speed)
> Defines the animation speed (in FPS).

`speed` (number): The speed of animation.
***
#### object:setRange(range)
> Defines the range of animation.

`range` (number): The range of animation.
***
#### object:isPlaying()