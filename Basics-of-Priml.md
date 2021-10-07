## Priml documentation

Priml is a stack-oriented language, and as such operates on a stack-based last-in-first-out memory layout.

```basic
? this is a comment
? comments in Priml can be both inline and multiline

sub start
    1 2 3
    ? by writing a literal number, you're pushing it on the stack
    ? the stack now looks like this: 1 2 3 (remember the LIFO rule)

    +
    ? when you write an arithmetic operator (+ - * /), you're applying that to the last item in the stack
    ? the stack now looks like this: 1 5    <--- notice how 2 and 3 added together
endsub
```