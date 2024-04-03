_color_ **cls** ( color -- ) \
Clears the screen to the passed color (0-15)

_color_ **setcolor** ( color -- ) \
Sets the color for subsequent drawing operations (0-15)

_x1_ _y1_ _x2_ _y2_ **draw_line** ( x1 y1 x2 y2 -- ) \
Draws a line between two points in the current color.

_x_ _y_ _w_ _h_ **draw_rect** ( x y w h ) \
Fills a rectangle w x h pixels at location x y with the current color.

_x_ _y_ _w_ _h_ _index_ **draw_sprite** ( x y w h index -- ) \
Draws the sprite pointed to by the given index at location X and Y. The sprite will be sized W x H 8x8 blocks.

_x_ _y_ _str_ **draw_text** ( x y str -- ) \
Draw a text string at the given location

**buttons** ( -- button ) \
Returns a bitmask of the currently held buttons

_frequency_ _duration_ **beep** ( freq dur -- ) \
Makes a sound with the given frequency and duration (in milliseconds)

----
Standard Words

**begin** ( -- )  \
Start of a loop

**char** _value_ ( -- ) \
Return the character code of the first letter of the first word.

_predicate_ **until**  ( predicate -- ) \
If predicate is true, branch back to the corresponding begin, otherwise fall through.

_predicate_ **while** ( predicate -- ) \
While goes at the beginning of a loop, after begin. If the predicate is true, continue with the body, else, jump past the next repeat.

_predicate_ **repeat** ( -- ) \
Jump to the corresponding begin.

_limit_ _start_ **do** ( limit start -- ) \
Beginning of a loop with a fixed repetitions.

**loop** ( -- ) \
End of a do loop, branch back up to the do statement

**i** ( -- loop_index ) \
Get the index of the innermost do loop.

**j** ( -- loop_index ) \
Get the index of the enclosing do loop (for a nested loop)

e.g.
```
10 0 do
    10 0 do
       i * j .
    loop
loop
```

_predicate_ **if** ( predicate -- ) \
If the predicate is true, execute the following block.

_predicate_ **else** ( -- ) \
Follows an if block, this executes if the value is not true

_predicate_ **then** ( -- ) \
Ends an if block. 

e.g. 
```
foo @ 0 > if
   dosomething
else 
   dosomethingelse
then
```

_count_ **allot** ( count -- ) \
Allocate _count_ contiguous word (4-byte) sized memory entries.

**variable** _name_ ( -- ) \
Create the variable with the given name and allocate space for it 

_offset_ **pick** ( index -- value ) \
Select the nth value pushed on the stack.

_src_ _dest_ _count_ **copy_memory** ( src dest count -- ) \
Copy _count_ words of memory from _src_ to _dest_ (each word is a 4 byte aligned value)

_address_ _count_ **zero_memory** ( address count -- ) \
Zero out _count_ words of memory at _address_ to _address_ + _count_ (each word is a 4 byte aligned value)

**random** ( -- value ) \
Select a random value, 0 - 0x7fffffff

_address_ **+!** ( address -- ) \
Increment the value at the given address and write back to memory.

_value_ **case** ( value -- ) \
Begins a multi-way select

_value_ **of** ( value -- ) \
Inside a case statement, is used to start a specific handler.

**endof** ( -- ) \
Paired with of statement.

**endcase** ( -- ) \
Paired with case statement

e.g.

```
foo @ case
   1 of 
       dosomething
   endof
   2 of 
       dosomethingelse
   endof
endcase
```

**dup2** ( a b -- a b a b ) \
Duplicate top two items on stack

**hex** ( -- ) \
Set base to 16

**decimal** ( -- ) \
Set base to 10

**binary** ( -- ) \
Set base to 2

**create** _name_ ( -- ) \
Adds a new name to the dictionary and sets its address to _here_.

_value_ **constant** _name_ ( value -- ) \
Creates a new constant identifier and sets its value to the top value on the stack.

**+** ( a b -- sum ) \
Adds the top two values on the stack

**-** ( a b -- difference ) \
Subtracts the top two values on the stack

* ( a b -- product) \
Multiplies the top two values on the stack.

**/** ( a b -- quotient) \
Divides the top two values on the stack.

**mod** ( a b -- modulus ) \
Divides the top two values on the stack and pushes the remainder.

**dup** ( a b -- a b b ) \
Duplicates the top value on the stack.

**or**  ( a b -- result ) \
Performs bitwise OR of the top two values on the stack

**and** ( a b -- result ) \
Performs bitwise AND of the top two values on the stack

**xor** ( a b -- result ) \
Performs bitwise XOR of the top two values on the stack.

**immediate** ( -- ) \
Causes the last compiled word to be executed during compile time when encountered.

**c@** ( address -- value ) \
Reads the byte at the given address.

**c!** ( value addres -- ) \
Writes the byte at the given address.

**s"** ( -- pointer length ) \
Starts a string (terminated with another quote)

e.g. 
```
   s" this is a string"
```

**dsp@** ( -- stack_ptr ) \
Pushes the current stack pointer address on the stack

**rot** ( a b c -- b c d ") \
Rotates the top three items on the stack

**rot** ( a b c -- c a b ") \
Rotates the top three items on the stack in the reverse direction as rot.

**>r** ( a -- ) \
Pop a value off the operand stack and push on the return stack

**r>** ( -- a ) \
Pop a value off the return stack and push onto the operand stack.

**exit** ( -- ) \
Return from the current executing word to the caller

**0branch** ( val -- ) \
If the current top of stack is zero, branch to the address in the next compiled word

**branch** ( -- ) \
Branch unconditionally to the next compiled word

**!** ( value address -- ) \
Write a word to memory

**@** ( address -- value ) \
Read a word from memory

**'** ( -- address ) \
Push the address of the next word onto the stack

**here** ( -- address ) \
Push the address where the next word will be compiled

**,** ( value -- ) \
Write the current top of stack value into the next compiled address **here** and increment **here**.

**drop** ( a b -- a ) \
Remove the top value on the stack.

**swap** ( a b -- b a ) \
Exchange the top two values on the stack.

**over** ( a b -- a b a ) \
Take the value under the top stack value and push onto the top.

**base** ( -- ) \
Variable that represents the current base for numeric constants.

**state** ( -- ) \
1 if currently compiling a word, 0 if interpreting

**:** _name_ ( -- ) \
Start compiling a new word

**;** ( -- ) \
Finish compiling current word.

**=** ( a b -- result ) \
**>** ( a b -- result ) \ 
**>=** ( a b -- result ) \
**<** ( a b -- result ) \
**<=** ( a b -- result ) \
**<>** ( a b -- result ) \
Pop top two values from stack, if the comparison is true push 1 else 0.
