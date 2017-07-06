# The Art of a ".wamn"
## What is a ".wamn"
A ".wamn" is simply a text file that contains all the necessary information for your animations. This includes a string to the directory of the spritesheet you plan to use, a set of quads each with a name to be used in your animation as frames, and the animations themselves.
_NOTE: Your animation file does not actually have to have the ".wamn" extension and can just be a simple ".txt" file if you wish._
## Creating an animation
The first line in your animation file is dedicated to telling where the spritesheet file you plan on using is. This will load the spritesheet into LOVE2D as an image to be used for the animations. It should look something like this:

`path/to/your/image.png`

The second line is dedicated to declaring the quads for your animation to be used as unique frames of animation. The first parameter is the name that is given to the sprite to be used in the animation. The second and third parameters are the x and y position on the image for the quad, while the fourth and fifth are the width and height of the quad, respectively. Read more on LOVE2D quads [here](https://love2d.org/wiki/love.graphics.newQuad). It will look something like this:

`f1,0,0,32,32;f2,32,0,32,32;f9,256,0,32,32`

The third line and onward is dedicated to the animations that you want to make. The first parameter is the name parameter for the animation, followed by a colon:

`animation1:`

Making a frame can be a bit complicated but shouldn't be too hard once you understand it. Here is a simple animation written out:

`animation1:d=0.06,i=f1,x=90,y=120,r=0.5,ox=90,oy=120;i=f2,r=1;i=f1,r=-1;i=f9,r=-0.5`

Each frame of the animation is separated by a semicolon(;). During each frame, if you want a value to change, you simply use the value's identifier and set it equal to what you want the value to be. Here are all the identifiers:

    d = duration of frame (default = 0)
    i = quad to use during frame (no default)
    x & y = position (0,0)
    r = rotation (0)
    sx & sy = scale (1,1)
    ox & oy = offset position (0,0)
    kx & ky = shear factor (0,0)

If a value doesn't change, you don't need to set it again until it changes again. You also don't need to set values that you want to keep at the default value.

The end result of the animation is something like this:

    path/to/your/image.png
    f1,0,0,32,32;f2,32,0,32,32;f9,256,0,32,32
    animation1:d=0.06,i=f1,x=90,y=120,r=0.5,ox=90,oy=120;i=f2,r=1;i=f1,r=-1;i=f9,r=-0.5