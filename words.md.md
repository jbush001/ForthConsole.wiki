
**begin** ( -- ) 
Start of a loop

_predicate_ **until**  ( predicate -- )
If predicate is true, branch back to the corresponding begin, otherwise fall through.

_predicate_ **while** ( predicate -- )
While goes at the beginning of a loop, after begin. If the predicate is true, continue with the body, else, jump past the next repeat.

_predicate_ **repeat** ( -- )
Jump to the corresponding begin.

_limit_ _start_ **do** ( limit start -- )
Beginning of a loop with a fixed repeitions.

**loop** ( -- )
End of a do loop, branch back up to the do statement

**i** ( -- loop_index )
Get the index of the innermost do loop.

**j** ( -- loop_index )
Get the index of the enclosing do loop (for a nested loop)

_predicate_ *if* ( predicate -- )
If the predicate is true, execute the following block.

_predicate_ *else* ( -- )
Follows an if block, this executes if the value is not true

_predicate_ *then* ( -- )
Ends an if block. 

_count_ *allot* ( count -- )
Allocate _count_ contiguous word (4-byte) sized memory entries.

*variable* _name_ ( -- )
Create the variable with the given name and allocate space for it 



