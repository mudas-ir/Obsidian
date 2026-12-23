# C Storage Classes
# 1. What are Storage Classes in C?

Storage classes define the **lifetime**, **visibility**, and **memory location** of variables.

There are four main storage class specifiers in C:

| Storage class | Keyword    |
| ------------- | ---------- |
| Automatic     | `auto`     |
| Register      | `register` |
| Static        | `static`   |
| External      | `extern`   |

#### Difference Between Scope and Storage Classes
**Scope** defines where a variable can be used, and **storage classes** define how long it lasts and where it's stored.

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
- Default value: Garbage value (not automatically zero).
- Storage duration: Automatic.
# 3. Register Storage Class (`register`)

The `register` keyword suggests that the compiler may store a variable in a CPU register for faster access.
### Example
```c
int main() 
{
  register int counter = 0;
  printf("Counter: %d\n", counter);
  return 0;
}
```
Important properties:
- Scope: Block scope.
- Lifetime: Until the block execution ends.
- Default value: Garbage.
- Storage duration: Automatic.
- Compiler may ignore the register suggestion.
- You cannot apply the unary address-of operator (`&`) to a variable declared with `register`.

#### Why can't we use `&` with register variables?
Because C does not allow you to take the address of an object declared with the `register` storage class specifier.

Example:
```
int main()
{
    register int x = 10;
    printf("%p", (void *)&x); // Compilation constraint violation
    return 0;
}
```

Important: Don't say that a register variable is guaranteed to be stored in a CPU register. The compiler decides whether to honor the suggestion.

# 4. Static Storage Class (`static`)

Very important:
It has two important uses:
- **Static local variables** keep their value between function calls.
- **Static global variables/functions** are not visible outside their file.

Let's understand both separately.
## Static local variable
A static local variable retains its value between function calls.
### Example

```c
void count() 
{
  static int myNum = 0; // Keeps its value between calls
  myNum++;
  printf("num = %d\n", myNum);
}

int main() 
{
  count();
  count();
  count();
  return 0;
}
```

Result:

```
num = 1
num = 2
num = 3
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

### What is the difference between a local variable and a static local variable?

Answer:
A normal local variable is created whenever its block is entered and its lifetime ends when the block is exited. A static local variable has block scope but exists throughout the program execution and retains its value between function calls.

## B. Static global variable

When you declare a global variable with `static`, it becomes accessible only within the same source file.
### Important concept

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

The `extern` keyword tells the compiler that a variable or function is defined in another file.

It is commonly used when working with **multiple source files**.

File 1: `main.c`
```c
#include <stdio.h>

extern int shared;  // Declared here, defined in another file

int main() {
  printf("shared = %d\n", shared);
  return 0;
}
```

File 2: `data.c`
```c
int shared = 50;  // Definition of the variable
```

### Important properties

- `extern` generally declares an object with external linkage.
- It does not create a new definition when used as a normal `extern` declaration without an initializer.
- It does not allocate a separate variable for every source file.
- Global variables have static storage duration, whether declared with `extern` or not.

### Question: What is the difference between `static` and `extern`?

| static                                      | extern                                                 |
| ------------------------------------------- | ------------------------------------------------------ |
| At file scope, provides internal linkage    | Typically declares an externally linked object         |
| Used to restrict access to a source file    | Used to refer to a definition elsewhere                |
| Static local variables retain their values  | Does not itself create a separate variable             |
| Static objects have static storage duration | Referenced global objects have static storage duration |

# 6. Most Important Difference: Scope vs Lifetime

Interviewers often ask this as a follow-up question.
Don't confuse these two concepts.

Scope: Where can you access a variable?
Lifetime: How long does that variable exist?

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


# 9. Additional Questions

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

```
int x;

int main()
{
    printf("%d", x);
}
```
Output:
```
0
```

Q9. What is the difference between declaration and definition?
```
extern int x;  // Declaration, normally not a definition

int x = 10;    // Definition
```

A definition creates the object. An `extern` declaration tells the compiler about an object defined elsewhere.

Q10. Can static variables be modified?

Yes. `static` does not mean constant. It means static storage duration and, depending on where it is declared, internal linkage or block scope.

# What else should i learn
Storage classes are one part of C fundamentals. I recommend preparing these topics next:

1. Pointers and double pointers.3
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
