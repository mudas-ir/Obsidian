# C Storage Classes
# 1. What are Storage Classes in C?

Storage classes in C define the scope, lifetime, visibility, and storage behavior of variables and functions.

In simple words, storage classes tell us:

1. Scope: Where can I access the variable?
2. Lifetime: How long will the variable exist?
3. Linkage: Can other files access the same variable or function through its name?
4. Storage duration: How long does the object's storage exist?

C has four traditional storage class specifiers that you should know for interviews:

|Storage class|Keyword|
|---|---|
|Automatic|`auto`|
|Register|`register`|
|Static|`static`|
|External|`extern`|

Let's understand each one with programs.

# 2. Automatic Storage Class (`auto`)

This is the default storage class for local variables.

### Example
c
```
#include <stdio.h>

int main()
{
    auto int a = 10;
    printf("%d", a);
    return 0;
}
```

Output:
text
```
10
```
Here:
- `auto` means automatic local variable.
- Scope: Block scope.
- Lifetime: Until execution leaves the block.
- Default value: Indeterminate (not automatically zero).
- Storage duration: Automatic.

Important interview point:
You don't need to write `auto` explicitly. Local variables declared without a storage class specifier are automatic by default.

c

```
int main()
{
    int x = 10;       // Same as auto int x = 10
    auto int y = 20;

    return 0;
}
```

Both `x` and `y` are automatic variables.

# 3. Register Storage Class (`register`)

The `register` keyword suggests that the compiler may store a variable in a CPU register for faster access.

### Example

c

Output:

text

```
10
```

Important properties:

- Scope: Block scope.
- Lifetime: Until the block execution ends.
- Default value: Indeterminate.
- Storage duration: Automatic.
- Compiler may ignore the register suggestion.
- You cannot apply the unary address-of operator (`&`) to a variable declared with `register`.

### Interview question: Why can't we use `&` with register variables?

Because C does not allow you to take the address of an object declared with the `register` storage class specifier.

Example:

c

```
int main()
{
    register int x = 10;

    printf("%p", (void *)&x); // Compilation constraint violation

    return 0;
}
```

2-year experience interview tip: Don't say that a register variable is guaranteed to be stored in a CPU register. The compiler decides whether to honor the suggestion.

# 4. Static Storage Class (`static`)

Very important for interviews

The `static` keyword is one of the most frequently asked C interview topics.

It has two important uses:

1. Static local variables.
2. Static global variables.

Let's understand both separately.

## A. Static local variable

A static local variable retains its value between function calls.

### Example

c

Output:

text

```
1
2
3
```

### Why does this happen?

Normally, local variables are created with automatic storage duration.

But when we declare a local variable as `static`:

- Its scope remains local to the function.
    
- Its lifetime becomes the entire execution of the program.
    
- It is initialized only once.
    
- It retains its value between function calls.
    
- If not explicitly initialized, its initial value is zero.
    

Look at this comparison:

| Property                     | Normal local      | Static local             |
| ---------------------------- | ----------------- | ------------------------ |
| Scope                        | Block             | Block                    |
| Lifetime                     | Until block exits | Entire program execution |
| Default initial value        | Indeterminate     | Zero                     |
| Retains value between calls? | No                | Yes                      |
|                              |                   |                          |

### Interview question: What is the difference between a local variable and a static local variable?

Answer:

A normal local variable is created whenever its block is entered and its lifetime ends when the block is exited. A static local variable has block scope but exists throughout the program execution and retains its value between function calls.

## B. Static global variable

When you declare a global variable with `static`, it becomes accessible only within the same source file.

Example:

file1.c

c

file2.c

c

```
extern int value;

int main()
{
    printf("%d", value);

    return 0;
}
```

Here, `file2.c` cannot access the `value` defined in `file1.c` through external linkage.

Why?

Because `static` at file scope gives the variable internal linkage.

### Important interview concept

|Declaration|Linkage|
|---|---|
|Global variable without static|External linkage|
|Global variable with static|Internal linkage|
|Local variable|No linkage|
|Static local variable|No linkage|

Remember this difference:

- Static local variable → preserves its value.
    
- Static global variable → restricts visibility to the current source file.
    

These are two different benefits of `static`.

# 5. External Storage Class (`extern`)

Very important for interviews

The `extern` keyword is used to declare a variable or function that is defined elsewhere.

It is commonly used when working with multiple C source files.

### Example

Suppose you have two files.

file1.c

c

```
int number = 100;
```

file2.c

c

Output:

text

```
100
```

### How does it work?

- `file1.c` defines the variable `number`.
    
- `file2.c` declares that `number` is defined somewhere else using `extern`.
    
- During linking, the linker resolves the reference to the definition.
    

### Important properties

- `extern` generally declares an object with external linkage.
    
- It does not create a new definition when used as a normal `extern` declaration without an initializer.
    
- It does not allocate a separate variable for every source file.
    
- Global variables have static storage duration, whether declared with `extern` or not.
    

### Interview question: What is the difference between `static` and `extern`?

|static|extern|
|---|---|
|At file scope, provides internal linkage|Typically declares an externally linked object|
|Used to restrict access to a source file|Used to refer to a definition elsewhere|
|Static local variables retain their values|Does not itself create a separate variable|
|Static objects have static storage duration|Referenced global objects have static storage duration|

# 6. Most Important Interview Difference: Scope vs Lifetime

Interviewers often ask this as a follow-up question.

Don't confuse these two concepts.

Scope: Where can you access a variable?

Lifetime: How long does that variable exist?

Consider:

c

Output:

text

```
11
12
```

Here:

- Scope of `x`: Only inside `test()`.
    
- Lifetime of `x`: Entire program execution.
    

So remember:

Scope and lifetime are completely different concepts.

A variable can have local scope but program-long lifetime.

# 7. Quick Revision Table

This is the table I recommend memorizing before your interview.

|Feature|auto|register|static local|extern|
|---|---|---|---|---|
|Scope|Block|Block|Block|Depends on declaration|
|Storage duration|Automatic|Automatic|Static|Usually static for objects|
|Default initialization|Indeterminate|Indeterminate|Zero|Depends on definition|
|Retains value between function calls|No|No|Yes|Depends on referenced object|
|Linkage|None|None|None|Usually external|

Note: `static` at file scope is different from `static` at block scope. Its scope is file scope in the former case and block scope in the latter.

# 8. Tricky C Interview Programs

Now let's test whether you can predict outputs. These are the types of questions interviewers ask candidates with 1–3 years of experience.

## Program 1: Static variable inside a function

c

What is the output?

Think before revealing the answer.

Show answer

## Program 2: Normal local variable

c

Show answer

## Program 3: Static global variable

c

Show answer

## Program 4: Static variable initialization

c

Show answer

## Program 5: Register variable

c

Show answer

# 9. Additional Questions Interviewers May Ask

These are important for a 2-year experience interview.

Q1. Can we declare a static variable inside a function?

Yes. A static local variable has block scope and static storage duration.

Q2. Can we initialize a static variable inside a function?

Yes. It is initialized only once. Its initializer must satisfy the applicable constant-expression requirements.

Q3. Can we declare a global variable as static?

Yes. It gives the variable internal linkage, restricting its name's visibility to the current translation unit.

Q4. Can we use extern and static together for the same variable declaration?

No. They specify conflicting linkage properties and cannot be combined in one declaration.

Q5. Can we use static with a function?

Yes!

c

```
static void display()
{
    printf("Hello");
}
```

This makes the function accessible only within the current translation unit.

Q6. Is a static variable stored in stack or heap?

Neither is a requirement of the C language.

Static-storage-duration objects exist for the entire program execution. Compilers commonly place them in data or BSS sections, depending on initialization.

Q7. Does register guarantee faster execution?

No. It is only a suggestion to the compiler. Modern optimizing compilers make their own register allocation decisions.

Q8. What happens if we declare a global variable without initializing it?

It is zero-initialized.

c

```
int x;

int main()
{
    printf("%d", x);
}
```

Output:

text

```
0
```

Q9. What is the difference between declaration and definition?

c

```
extern int x;  // Declaration, normally not a definition

int x = 10;    // Definition
```

A definition creates the object. An `extern` declaration tells the compiler about an object defined elsewhere.

Q10. Can static variables be modified?

Yes. `static` does not mean constant. It means static storage duration and, depending on where it is declared, internal linkage or block scope.

# 10. Test Your Interview Knowledge

Now let's have a mini interview. Answer these questions without looking at the explanations above.

C Storage Classes Quiz

0/6 answered

Question 1. What will be the output?

void fun() { static int x = 0; x++; printf("%d ", x); } int main() { fun(); fun(); fun(); }

0 1 2

1 2 3

1 1 1

Compilation error

Question 2. Which storage class gives a global variable internal linkage?

auto

register

static

extern

Question 3. What is the default initial value of an uninitialized static variable?

Garbage value

1

0

Compilation error

Question 4. Can we use the address-of operator (&) on a register variable?

Yes, always

No

Only in main()

Only for pointers

Question 5. What is the lifetime of a static local variable?

Until function returns

Until block exits

Entire program execution

Until the next function call

Question 6. What does extern primarily indicate?

Variable is constant

Variable is defined elsewhere

Variable is stored in a CPU register

Variable is local

Submit answers

# 11. What else should you prepare for a 2-year C interview?

Storage classes are one part of C fundamentals. I recommend preparing these topics next:

1. Pointers and double pointers.
    
2. Static vs dynamic memory allocation.
    
3. Stack vs heap.
    
4. `const`, `volatile`, and `restrict`.
    
5. Arrays and pointers.
    
6. Structures and unions.
    
7. Function pointers.
    
8. Preprocessor directives and macros.
    
9. Memory alignment and padding.
    
10. Undefined behavior and dangling pointers.
    

One advanced note: In modern C (C11 and later), you may also encounter `_Thread_local`, which gives an object thread storage duration. The four traditional keywords are still essential for many interviews.

## My recommendation

Don't just memorize definitions. For a 2-year experience interview, you should be able to explain each storage class, write a small program, predict its output, and explain why.

Let's use this learning approach: Concept → Program → Output prediction → Interview question → Real-world application.

We can tackle pointers next, because pointers combined with storage duration, scope, and linkage are especially important in C interviews.
