# Snake Object
_snakeObject.js_


## Object Methods
> Direction (keyCode, key)

**Description:**

This function takes in two parameters. The pressed key code from event handling and a key object, both reside in `canvas.js`. The function sets the snake `direction` property as mentioned below.

**Parameters:**

- keyCode
- key

**What the function returns:**

Does not return any value. It sets the snake object property `direction` to one of the following four states:
_LEFT_, _RIGHT_, _UP_ or _DOWN_.
___
> DirectionChange (map)

**Description:**

This function takes in one parameter, map, wherein the GetBlockSize() function resides which defines the size of the units used. 

**What the function returns:**

Moves the head of the snake one unit in the current direction of movement, cf. Direction (keyCode, key).
___
> IsOutOfBounds (map)

**Description:**

This function takes in one parameter, map, wherein the width and height of the board is defined.

**What the function returns:**

Checks if the position of the head has the same x-coordinate or y-coordinate as either of the four walls.
___
> EatFood (food)

**Description:**

This function takes in one parameter, food, wherein the position of the current on-board food is stored.

**What the function returns:**

Checks if the position of the head matches with the x-coordinate and y-coordinate of the current food.
___
> IncrementTail()

**Description:**

This function takes in no parameters.

**What the function returns:**

Defines variable headPosition with the current x- and y-coordinates of the head, cf. positions. Then proceeds to unshift the headPosition and check whether or not the length of the Snake object-array.
___
> IsSnakeTouchingItself()

**Description:**

This function takes in no parameters.

**What the function returns:**

Loops through the x- and y- coordinates of every tail joint and checks if the head has the same position as any of them. 