This page records questions I am facing.

## Test Parser in a More Serious way
Currently the parser is tested with a hand-written unit test. It has the following problem:

1. Unit test has not covered all codes, not to mention all cases.
2. I have not tested invalid inputs.
3. No consideration of error messages.

One potential improvement is to rewrite part of this parser into a bidirectional parser-pretty printer. How to implement this bijective “function” (maybe not a function, since it is more likely composed of ``Parser [Token] Program`` and ``(->) Program [Token]``) remains a big question. Maybe I should try to use a free monad to encode a CFG-like grammar and write different interpreters for each task.

Besides, note that parser should never waste too much time of mine.

## Post Parsing Processing
Known processing after parsing:

1. Construct an information table, for type annotations, type declarations, associativity and precedency declarations, et cetera.
2. Resolve expressions with operators.

## Type Checker

Do we need to do dependency analysis before type checks the program? If not, when should we generalize a top level definition? It seems that most literatures out there only concerns ``let`` with single binding, which may or may not cause a problem. Still, the order matters: in ``let ... in`` variables in environments are already type-checked before the compiler infer types for the expression after ``in``.