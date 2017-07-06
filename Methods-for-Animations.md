# Methods for Animations
animation = wave2d:new(s)

	- s = string to the .wamn file

animation:update(dt)

	- allow the frames to update with deltatime
	
animation:draw(x,y,r,sx,sy,ox,oy,kx,ky)

	- draw function. all these variables are added to the existing variables in the animation
	
animation:toggle(b)

	- toggles the animation update on or off, or unless b = true for on or false for off
	
animation:reset()

	- resets current animation, starting from deltatime=0 and frame=0
	
animation:setFrame(i)

	- set the frame number

animation:setDT(i)

	- set the deltatime
	
animation:setAnimation(s,b)

	- set the animation with string s. must be defined in .wamn (animation1,animation2,etc.)

	- if b is true, then the frame counter and deltatime wont be reset on changing the animation.

animation:getFrame()

	- get the frame

animation:getDT()

	- get the time

animation:getAnimation()

	- get the name