### What is an Algorithm? 

A finite, ordered sequence of well defined instructions that transforms an input into the desired output.
1. Finite - steps must eventually end. 
2. ordered - sequence matters
3. well defined - Each instruction should be clear 
4. Input - Every algorithm starts with some input 
5. output - produces an output

Computer Science isn't just about solving problems, it is about solving them efficiently

Programming is not writing the code 
1. Understanding the problem 
2. Designing a solution | Algorithm (don't skip this) 
3. Converting the Algorithm into code

### Time complexity

The amount of work grows with the input grows 
Ex: printing- if n=5 -5 times, if n= 6 --> 6 times.   ---- O(n) 
the work grows linearly with the input

Big-O measures growth of work, not exact execution time

### O(1)

Not one second or one operation
An operation is O( 1 ) when the amount of. stays essentially the same, regardless of how large the input becomes 
Example: Instagram searching user profile

### Arrays

one variable that holds many values 
it stores them continuously in memory 

Every value is next to the previous one, this is called contiguous memory 
**Address = Start + (index x size)**

Array access - 0(1) because of index search
Insertion at the beginning is O(n)

**Why don't arrays start at 1?** 
The Address = start + (Index x Size) 
If index=1, then would skip very first memory location
With Index=0, it maps directly to the first element 
One of the reason many languages use zero-based indexing

Arrays are 0(1) because elements are stored contiguously and their address can be calculated directly 

