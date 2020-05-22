DoodleBox comes with a basic 2d vector library. It can create vectors, And do various maths on them.

To reference the library you use `vec`, You don't have to load it into your project.

Vectors are objects, And various methods can be called on them. These are listed below.

# Creating vectors
## vec.new(x, y)
Creates and returns a new vector object. The x and y arguments are optional, If none are provided they're initialised at 0.
`myVector = vec.new()`


### In the following functions, `v1` and `v2` must be vector objects!
## vec.add(v1, v2)
Returns a new vector which is the result of adding v1 and v2 together.

## vec.subtract(v1, v2)
Returns a new vector which is the result of subtracting v1 from v2.

## vec.multiply(v1, v2)
Returns a new vector which is the result of multiplying v1 by v2.

## vec.divide(v1, v2)
Returns a new vector which is the result of dividing v1 by v2.

## vec.angle(v1, v2)
Returns the angle between v1 and v2

## vec.dist(v1, v2)
Returns the distance between v1 and v2

# Manipulating vectors
The following functions are methods of the vector object.
Example: `myVector:setLength(12)`


## vec:set(x, y)
Sets the values of the vector. The arguments are optional, If they're not provided they default to 0.

## vec:setLength(l)
Sets the length of a vector.

## vec:setAngle()
Sets the angle of a vector.

## vec:add(v)
Adds `v2` to the vector `vec`. `v` can either be another vector, Or a number.

## vec:sub(v)
Subtracts `v2` from the vector `vec`. `v` can either be another vector, Or a number.

## vec:mult(v)
Multiplies the vector `vec` by `v`. `v` can either be another vector, Or a number.

## vec:div(v)
Divides the vector `vec` by `v`. `v` can either be another vector, Or a number.

## vec:limit(v)
Limits the length of the vector `vec` to `v`. `v` must be a number. 
