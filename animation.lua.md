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
> Create an animation using an image sequence. Returns a sequence animation object.

`sequence` (table): A table containing a sequence of drawable objects.

`speed` (number): The speed of animation in FPS. Defaults to 30.

`range` (number): The range of animation. Defaults to #sequence.
***
#### animation.newSheet(sheet, width, height, speed, range)
> Create an animation using a sprite sheet. Returns a sheet animation object.

`sheet` (texture): A drawable object containing the sprite sheet to be animated.

`width` (number): The width of each sprite.

`height` (number): The height of each sprite.

`speed` (number): The speed of animation in FPS. Defaults to 30.

`range` (number) : The range of animation. Defaults to imageWidth/width * imageHeight/height.

## General
These functions works for all animation types. All setters returns itself, so you can chain functions.

#### object:update(dt)
> Updates the animation.

`dt` (number): Delta time.
***
#### object:draw(...)
> Draws animation.

`...` (mixed): The same arguments you would pass to love.graphics.draw(), except the first (texture) argument. You can use quads in sequence animations only.
***
#### object:play()
> Plays the animation. If animation has ended, then return to the first frame. Returns self (table).
***
#### object:pause()
> Pauses the animation. Returns self (table).
***
#### object:stop()
> Pauses the animation and return to the fist frame. Returns self (table).
***
#### object:setLoop(state)
> Loops the animation. Returns self (table).

`state` (boolean): True if animation can be looped, false otherwise.
***
#### object:setRewind(state)
> Rewind the animation.  Returns self (table).

`state` (boolean): True to rewind animation, false to play normally.
***
#### object:setFrame(frame)
> Jumps animation to a specific frame. Returns self (table).

`frame` (number): The frame to jump to.
***
#### object:setSpeed(speed)
> Defines the animation speed in FPS. Returns self (table).

`speed` (number): The speed of animation.
***
#### object:setRange(range)
> Defines the range of animation. Returns self (table).

`range` (number): The range of animation.
***
#### object:isPlaying()
> returns whether the animation is playing or not (boolean).
***
#### object:isLooping()
> returns whether the animation is looping or not (boolean).
***
#### object:isRewinding()
> returns whether the animation is rewinding or not (boolean).
***
#### object:getFrame()
> returns the current animation frame (number).
***
#### object:getSpeed()
> returns the animation speed (number)
***
#### object:getRange()
> returns the animation range (number).
***
#### object.OnComplete = function() end
> Calls a function when animation ends, even if animation is looping.
***
#### object.onFrameChange = function() end
> Calls a function when the frame is changed.
***
## Sequence animation functions
These functions works only for sequence animation objects. All setters returns itself, so you can chain functions.

#### object:setImage(image, frame)
> Changes a specific frame image. Returns self (table).

`image` (texture): The image to change to.

`frame` (number): The selected frame. Defaults to current frame.
***
#### object:setAllImages(sequence)
> Changes the animation sequence. Returns self (table).

`sequence` (table): A table containing a sequence of drawable objects.
***
#### object:getImage(frame)
> returns a specific image frame (texture).

`frame` (number): The selected frame. Defaults to current frame.
***
#### object:getAllImages()
> Returns all the images in the animation (table).

## Sheet animation functions
These functions works only for sheet animation objects. All setters returns itself, so you can chain functions.

#### object:setSheet(sheet)
> Changes the sprite sheet to be animated. Returns self (table).

`sheet` (texture): A drawable object containing the sprite sheet to be animated.
***
#### object:setSpriteSize(width, height)
> Defines the size of each sprite

`width` (number): The width of each sprite. Defaults to current width.
`height` (number): The height of each sprite. Defaults to current height.
***
#### object:getSheet()
> Returns the sprite sheet being animated.
***
#### object:getSize()
> Returns the size of each sprite.