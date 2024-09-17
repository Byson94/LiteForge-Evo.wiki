**This page will walk through all the features of the engine to get you started!!**
***
NOTE: Currently this page is not being updated correctly due to the development of the engine so the tutorials would not be in proper order and would be in random order!

## Collision detection

- Currently in the engine collision detection is very limited and does not support on the visual editor! you would need to use "JavaScript" for it.


### **1. Setting Collision Check Interval**

The setCollisionCheckInterval() function allows you to control how frequently collision detection checks are performed. This is crucial for balancing performance and responsiveness.

**Usage Example:**

``` js
// Set the collision check interval to 1 second (1000 milliseconds)
setCollisionCheckInterval(1000);

// Change the collision check interval to 500 milliseconds
setCollisionCheckInterval(500);
```

**Explanation:**

**Initial Setup:** 

When you first call setCollisionCheckInterval(1000), it sets the collision check interval to 1 second. This means that every 1 second, the engine will check for collisions between objects.

**Dynamic Update:**

If you want to change the collision check rate, call setCollisionCheckInterval(newInterval) with a new interval value in milliseconds. For example, setCollisionCheckInterval(500) updates the interval to 500 milliseconds, meaning collisions will be checked twice as often as before.

### **2. Checking Collisions Between Specific Objects**

The objectsCollidedTogether() function is used to check if two specific objects have collided. This is useful for handling interactions between particular objects in your game.

**Function Definition:**

```js
function objectsCollidedTogether(spriteName1, spriteName2) {
    const shape1 = collisionShapes[spriteName1];
    const shape2 = collisionShapes[spriteName2];
    
    if (shape1 && shape2) {
        return isColliding(shape1, shape2);
    } else {
        console.error('One or both sprite IDs are invalid.');
        return false;
    }
}
```

**Usage Example:**

```js
// Check if objects with IDs 'player' and 'enemy' are colliding
if (objectsCollidedTogether('player', 'enemy')) {
    console.log('Player and Enemy have collided!');
    // Handle collision, e.g., reduce health, trigger animation, etc.
}
```

**Explanation:**

_**Function Call:**_ objectsCollidedTogether('player', 'enemy') checks whether the objects with IDs 'player' and 'enemy' are currently colliding based on their registered collision shapes.

_**Return Value:**_ The function returns true if the two objects are colliding, otherwise false. You can use this result to trigger game logic, such as responding to collisions.

**Function Call:**

objectsCollidedTogether('player', 'enemy') checks whether the objects with IDs 'player' and 'enemy' are currently colliding based on their registered collision shapes.

**Return Value:**

The function returns true if the two objects are colliding, otherwise false. You can use this result to trigger game logic, such as responding to collisions.
Putting It All Together
Here’s a simplified example of how these functions might be used in a complete game scenario:

```js
// Set up collision detection with a 1-second interval
setCollisionCheckInterval(1000);

// Example game loop or update function
function gameLoop() {
    // Check for specific collisions
    if (objectsCollidedTogether('player', 'enemy')) {
        console.log('Collision detected between player and enemy!');
        // Implement collision response, such as game logic or animations
    }
    
    // Other game logic
}

// Periodically call the game loop function
setInterval(gameLoop, 1000);
```