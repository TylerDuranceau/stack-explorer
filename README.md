# Stack Explorer Assignment

## Overview
This assignment explores how function calls work at the stack level, demonstrating recursion, stack growth, stack overflow, and function pointer callbacks.

## Files in This Repository
- `stack_explorer.c`: Assignment file with TODO sections to complete
- `README.md`: This file

## What You Need to Do

Complete all TODO sections in `stack_explorer.c`:

1. **Part 1: Basic Recursion** - Implement factorial with stack visualization
2. **Part 2: Stack Depth Tracking** - Implement Fibonacci with recursion depth tracking
3. **Part 3: Stack Overflow Demo** - Create and fix stack overflow
4. **Part 4: Function Pointers** - Implement callback-based array processing
5. **Part 5: Event System** - Build callback registration and triggering

## Compiling and Running

**Mac/Linux:**
```bash
gcc stack_explorer.c -o stack_explorer
./stack_explorer
```

**Windows:**
```bash
gcc stack_explorer.c -o stack_explorer.exe
stack_explorer.exe
```

## Expected Output

Your completed program should show:
- Factorial calls with stack growing and shrinking
- Fibonacci recursion with depth tracking showing exponential growth
- Stack overflow crash (intentional), then safe version working
- Array processing with different callback functions
- Event system registering and triggering multiple callbacks

## Important Note on Part 3

Part 3 asks you to implement `infinite_recursion` which will deliberately crash your program with a stack overflow. This is expected! After observing the crash, comment out the call to `infinite_recursion` in main before continuing to test the rest of your code.

## Submission

Submit:
1. GitHub repository URL with your completed `stack_explorer.c`
2. Reflection document (`reflection.txt` or `reflection.md`) with 350-500 words

- Stack Mechanics

When I ran the recursive factorial function, the print statements clearly showed how the call stack works. Each time the function called itself, it printed a message before finishing the previous call. This created a visible pattern where the stack grew as new calls were added. Once the base case was reached, the function began returning values, and the output showed the stack shrinking step by step as each call completed.

The Fibonacci function made this even more obvious. Because each call creates two more calls, the output quickly became much larger. The depth tracking showed how deep the recursion went, and the maximum depth increased quickly as the input grew. This demonstrated how recursion can expand rapidly even with small inputs.

When I ran the infinite recursion function, the program printed increasing values until it suddenly crashed with a segmentation fault. This happened because there was no base case, so the function kept calling itself until the stack ran out of memory. After adding a proper base case in the safe version, the function stopped correctly and did not crash.

Each function call creates a stack frame. This frame stores the function parameters, the return address, and local variables. As more recursive calls are made, more stack frames are added. If too many accumulate, the program exceeds the available stack space and crashes.

- Recursion Costs

Factorial uses less stack space than Fibonacci for the same input because it only makes one recursive call at each step. This results in linear growth in stack depth. Fibonacci, on the other hand, makes two recursive calls at each step, which leads to exponential growth in the number of calls and deeper recursion overall.

Python limits recursion depth to prevent stack overflow errors like the one observed in this program. Without this limit, programs could easily crash due to excessive recursion. In C, there is no built in protection, so it is the programmer’s responsibility to ensure that recursion has a proper base case and does not grow too deep.

-Function Pointers and Callbacks

Function pointers allow a function to be passed as an argument to another function. This makes it possible to change behavior dynamically. In this program, the array processing function used different callbacks to double, square, or negate values. This shows how one function can be reused for multiple operations.

A real world example of callbacks is in graphical user interfaces. When a user clicks a button, a specific function is triggered to handle that event. Systems programmers use callbacks because they allow flexible and reusable code, even though they can be harder to read than direct function calls.
