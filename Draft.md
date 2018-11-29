## Intro

*Pdc* is both the name of a language and a compiler that compiles *Pdc* code into PDP-11 assembler. You will need to compile assembler to machine code. *Pdc* will use *PDPy11* compiler if you don't pass any options.

The goal of *Pdc* is to privide maximal efficiency: the best performance and size. As we believe that developers can optimize better than a compiler, there are no optmization options
This allows you to write code that compiles directly to assembler, without having to think about possible ineffiency.


## Tutorial

*Pdc* code is divided into functions. The main function is called `main`. This is a special function that will be inaerted to the very beginning of the compiled file. Other functions are compiled in the order of their definition.

Inside functions, you define variables. Usually you'll use register variables. Here is some example code:

```c
void main() {
    word a: R0;
}
```

This will define a function called `main`, accepting no arguments and returning nothing. Inside it, we define `a` variable pointing to *R0* register. This means that from now on you will be able to use `a` instead of `R0`, like this:

```c
void main() {
    word a: R0 = 7; // this is the same as word a: R0; a = 7;
    word b: R1 = 2;
    a += b:
    word c: R2 = 5;
    c += a; // R2 contains 14 now
}
```