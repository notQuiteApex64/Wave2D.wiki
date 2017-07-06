# Using Your Animations
## Load up your Lua
First you must load up middleclass (for OOP animations) and then Wave2D. You can then open up your animation by using wave2d:new().

    function love.load()
        class = require "middleclass"
        require "wave2d"
        animation = wave2d:new("path/to/youranimation.wanm")
    end

This will read your animation file for you to use in LOVE2D. To actually show it and have it move, do this:

    function love.update(dt)
        animation:update(dt)
    end
    
    function love.draw()
        animation:draw()
    end

The update function is dedicated to updating it's timer for each frame with deltatime. You can also move the animation around by adding parameters to the animation:draw() function, which are the same parameters as LOVE2D's [draw function](https://love2d.org/wiki/love.graphics.draw).