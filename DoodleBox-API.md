In DoodleBox you can write regular old [löve](https://love2d.org/) code, But it has it's own API on top of it. The main purpose of it is to make the code more compact, And therefore faster to write.

The API is pretty heavily inspired by [Processing](https://processing.org/)

# Setup
## size(width, height)
This function sets the resolution of your project. It's a shorthand to `love.window.setMode()`, Though it doesn't pass on any flags.

## loadFile(path)
This is Doodle Box's version of `require()`. It loads a .lua file into your doodle. The file must be in the doodles project folder. 

 You can either use the extension 
`loadFile("myFile.lua")`
or not
`loadFile("myFile")`

# Graphics related functions
## clear()
Clears the canvas. The canvas is not cleared every frame by default.

## color(r, g, b, a)
Sets the current color. Anything drawn after calling this function will have the color set by it. It's a shorthand to [love.graphics.setColor](https://love2d.org/wiki/love.graphics.setColor), Though with some tweaks.
If only 1 value is provided, It will set a grayscale color with the brigntess of "r"
The default range of the RGBA values is 0-1. But this can be changed with colorRange()*.

## background(r, g, b, a)
Same as color(), But for the background color.

## randomColor()
Returns a random color in the form of a table
`{r, g, b, a}`

## mode(drawMode)
Sets the drawMode, Either "fill" or "line"

## circle(x, y, radius)
Draws a circle, Shorthand to `love.graphics.circle`. Note that it, As well as rect() doesn't have an argument for the drawMode, That is set with "mode(drawMode)"

## rect(x, y, width, height)
Draws a rectangle

## polygon(vertices)
Draws a polygon. "vertices" must be a table with alternating x and y coordinates for the vertices of your polygon.

## line(x1, y1, x2, y2)
Draws a line

# Math functions
## sin(), cos(), tan()
Your basic trigonometry functions, Shorthands to the lua math library

## normal(v, min, max)
Normalizes "v" to the range of 0 to 1.

## lerp(v, min, max)
Linear interpolation. 

## clamp(v, min max)
Clamps "v" to the range of min to max

## angle(x1, y1, x2, y2)
Returns the angle between x1, y1 and x2, y2 in radians

## dist(x1, y1, x2, y2)
Returns the distance betwen x1 ,y1, and x2, y2

# Global variables
Doodle box has a few global variables that can be useful for doodles

## width & height
The width and height of the doodle window

## mouseX & mouseY
The position of the mouse.

## PI & TWOPI
Pi and Pi * 2. Useful when dealing with angles
