## Functions

One of the most unique characteristics of Priml, that most stack-oriented programming languages lack, is the ability to write functions, or as they're called in Priml "sub" regions. Functions can be used for any purpose, e.g for writing small utilities, for doing calculations or for any chunk of code that repeats.
After the programmer declares a function, they can then call or directly jump to it. Again, this could be done for different purposes. By default Priml starts from the function labeled as "start".

## How to declare a function and call a function
```
sub my_func
    (`hello from my_func!` println) drop
endsub

sub start
    (gosub my_func)
endsub
```
Just as simple as that. What our function does, is push a string onto the stack and call "println". Then on its way to leave it drops the string, making it possible to be called without worrying about the stack. Then we've called our function by writing `gosub my_func`.