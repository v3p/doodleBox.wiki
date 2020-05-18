Doodle Box comes with a bunch of functions often useful in code doodles, Some are custom, Others are shorthands to standard löve and lua functions.

# size(width, height)
This function sets the resolution of your doodle once you run it. It's a shorthand to love.window.setMode(), Though it doesn't pass on any flags, There's other functions for fullscreen etc.

# loadFile(path)
This is Doodle Box's version of 'require()'. It loads a .lua file into your doodle. The file must be in the doodles project folder. (same folder as main.lua)

 You can either use the extension 
`loadFile("myFile.lua")`
or not
`loadFile("myFile")`

## Graphics related functions
# color(r, g, b, a)
Sets the current color. Anything drawn after calling this function will have the color set by it. It's a shorthand to love.graphics.setColor(), Though with some tweaks.
If only 1 value is provided, It will set a grayscale color with the brigntess of "r"
The default range of the RGBA values is 0-1. But this can be changed with colorRange()*.

# background(r, g, b, a)
Same as color(), But for the background color.

# randomColor(alpha)
Returns a random color in the form of a table
`{r, g, b, a}`
the "alpha" argument is optional, If one isn't provided it defaults to 1

## Global variables
Doodle box has a few global variables that can be useful for doodles

# width & height
The width and height of the doodle window

# PI & TWOPI
Pi and Pi * 2. Useful when dealing with angles