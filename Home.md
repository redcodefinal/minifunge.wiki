Welcome to the minifunge wiki!

Here's a list of commands!

* **0-9** Push a number (0-9) onto the stack
* **>** Change instruction direction right
* **<** Change instruction direction left
* **^** Change instruction direction up
* **v** Change instruction direction down
* **+** Pop a and b from stack, push a+b
* **-** Pop a and b from stack, push a-b
* \* Pop a and b from stack, push a\*b
* **\\** Pop a and b from stack, push a\\b
* **%** Pop a and b from stack, push a%b
* **!** Pop a, if a is 0, push 1, otherwise push 0
* **`** Pop a and b from stack, push 1 if b > a otherwise push 0
* **_** Horizontal if, pop a, if a is 0, change direction to right, otherwise change direction to left
* **|** Vertical if, pop a, if a is 0, change direction to down, otherwise change direction to up
* **:** Push a duplicate of the top stack value
* **=** Swap the two top stack values
* **$** Dump the top stack value (pop)
* **.** Pop stack and put it into the output
* **,** Pop stack and put it into the output as a character
* **&** Get a number (0-9) from the input and push it to the stack
* **~** Get a character from the input and push it to the stack
* **"string"** Push every character after beginning of " to stack until another " is encounters
* **[number]** Push the number as an integer in between the [ and ] to the stack
* **;** Pushes 0 if there is still input to be gathered, pushes 1 if there is no more input
* **?** Pushes 0 if there are items on the stack, 1 if there are no items on the stack
* **#** Jumps over the next command

NOTE: "gnirts" would push g first, then n, and so on. [123] would push 123 to the stack. Both behaviours can be changed by changing the direction.

Example:
XXXXXXv
@[123]<

would push 321 to the top of the stack

XXXXXXXv
@"back"<

would push k, then c, etc.