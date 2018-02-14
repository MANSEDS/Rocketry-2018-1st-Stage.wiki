# Ring Stack

Follows a similar philosophy to a ring queue (circular buffer) found here: https://en.wikipedia.org/wiki/Circular_buffer

Works in the same way as a usual stack in terms of push, pop, and top functions. However, this has only a predetermined number of elements that it can store with it overwriting the oldest element with the newest once it has been filled. This is advantageous for our applications as it reduces memory use and increases speed. Plus this allows us to automaticall have only the most recent information to hand. 

This is a templated class, which means it can store any object in it in in the same way that a vector does for example.

Part of the rkt namespace to distinguish between base functions and classes as well as the standard library. 

`rkt::ring_stack<int> example_stack{ 2 };
example_stack.push(1); 
example_stack.push(2);
int top_value = example_stack.top(); // Top value will be 2`

## Member Functions

constructor

empty

full

max_size

top

pop

