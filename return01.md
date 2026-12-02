# **Learning module: Understanding** `return` **in C**

We'll cover these concepts in order:

1.  **Basic meaning of return**
    
    What it does and why we need it.
    
    Started
    
2.  **Return vs printf**
    
    Why printing a value and returning a value are completely different.
    
3.  **Return vs no return**
    
    What happens when a function ends naturally.
    
4.  **Return types**
    
    `int`, `float`, `char`, `void`, etc.
    
5.  **Where does the returned value go?**
    
    Variables, expressions, and function calls.
    
6.  **Return immediately stops a function**
    
    What happens to statements written after return?
    
7.  **Returning from multiple conditions**
    
    `if`, `else`, loops and early returns.
    
8.  **Advanced concepts**
    
    Returning pointers, arrays-related behavior, recursion and embedded C examples.
    

Let's start with the concepts that beginners most frequently misunderstand.

# **Concept 1: Return vs printf**

This is extremely important.

Consider this program:

```
#include <stdio.h>

int add()
{
    printf("Hello");
    return 10;
}

int main()
{
    int x = add();

    printf("\n%d", x);

    return 0;
}
```

Output:

```
Hello
10
```

Let's understand why.

When `main()` executes:

```
int x = add();
```

It calls `add()`.

Inside `add()`:

```
printf("Hello");
```

This prints Hello on the screen.

Then:

```
return 10;
```

This sends 10 back to `main()`.

Now `main()` receives 10 and stores it in `x`.

So:

```
int x = 10;
```

Then it prints `x`.

**Important:** `printf()` displays something. `return` gives something back.

## **Try these three examples**

**Example A**

```
int fun()
{
    printf("100");
    return 50;
}

int main()
{
    int a = fun();
    printf("%d", a);
}
```

Output: `10050`

Why? First, `printf` displays 100. Then 50 is returned and printed by `main()`.

**Example B**

```
int fun()
{
    return 100;
}

int main()
{
    fun();
}
```

Output: Nothing.

Why? The function returns 100, but nobody stores, prints, or otherwise uses that value.

**Example C**

```
int fun()
{
    printf("Hello");
    return 100;
}

int main()
{
    fun();
    printf("World");
}
```

Output:

```
HelloWorld
```

The returned value 100 is ignored. But the printing inside `fun()` still happens.

# **Concept 2: Where does the returned value go?**

This is another common confusion.

Look at these examples.

**Example 1: Store in a variable**

```
int getNumber()
{
    return 25;
}

int main()
{
    int a = getNumber();
    printf("%d", a);
}
```

Output: `25`

The returned value is stored in `a`.

**Example 2: Directly print the returned value**

```
int getNumber()
{
    return 25;
}

int main()
{
    printf("%d", getNumber());
}
```

Output: `25`

Here, we didn't create a variable. We directly passed the returned value to `printf()`.

**Example 3: Use it in a calculation**

```
int getNumber()
{
    return 25;
}

int main()
{
    int result = getNumber() + 5;

    printf("%d", result);
}
```

Output: `30`

Why?

Think of this:

```
int result = 25 + 5;
```

The function call is replaced by its returned value in the expression.

**Example 4: Use it in another function**

```
int getNumber()
{
    return 25;
}

void display(int x)
{
    printf("%d", x);
}

int main()
{
    display(getNumber());
}
```

Output: `25`

Execution:

1.  `main()` calls `getNumber()`.
    
2.  `getNumber()` returns 25.
    
3.  That 25 is passed as an argument to `display()`.
    
4.  `display()` receives 25 in `x`.
    
5.  It prints 25.
    

This is how functions communicate with one another!

# **Concept 3: What happens after return?**

Look carefully at this program.

```
#include <stdio.h>

int fun()
{
    printf("A");

    return 10;

    printf("B");
}

int main()
{
    fun();
    return 0;
}
```

Output:

```
A
```

Why didn't B print?

Because:

```
return 10;
```

immediately terminates the current function.

The statement:

```
printf("B");
```

is never executed.

This is called an unreachable statement in this example.

Remember: `return` doesn't just send a value. It also ends the current function.

# **Concept 4: Return inside if-else**

Consider:

```
int check(int n)
{
    if(n > 10)
    {
        return 1;
    }
    else
    {
        return 0;
    }
}

int main()
{
    int result = check(15);

    printf("%d", result);
}
```

Output: `1`

Why?

-   `check(15)` is called.
    
-   Is 15 greater than 10? Yes.
    
-   So `return 1` executes.
    
-   The function ends immediately.
    
-   1 goes back to `main()`.
    

Now change:

```
int result = check(5);
```

Output: `0`.

Because 5 is not greater than 10.

Notice that both branches return a value, but only one branch executes.

# **Now test your understanding**

Don't guess. Trace each program line by line. Try answering before looking at the explanations.

**Understanding test**

7 / 7 answered

**Question** **1****.** **What is the output?**

int fun() {  
printf("Hi");  
return 20;  
}  
int main() {  
int x = fun();  
printf(" %d", x);  
}

Hi

20

Hi 20

20 Hi

**Correct**

printf inside fun prints Hi first. Then 20 is returned and stored in x. main prints 20.

**Question** **2****.** **What is the output?**

int fun() {  
return 10;  
}  
int main() {  
fun();  
printf("Hello");  
}

10

Hello

Hello 10

Nothing

**Correct**

The returned 10 is ignored. The next statement in main prints Hello.

**Question** **3****.** **Which statement is correct?**

return prints a value

printf sends a value to the calling function

return sends a value to the caller

return and printf are identical

**Correct**

return sends a value back to the caller. printf displays output.

**Question** **4****.** **What is the output?**

int fun() {  
printf("A");  
return 5;  
printf("B");  
}  
int main() {  
fun();  
}

AB

A

B

5

**Correct**

After return 5, the function immediately ends. B is never printed.

**Question** **5****.** **What is the output?**

int fun() {  
return 8;  
}  
int main() {  
int x = fun() * 2;  
printf("%d", x);  
}

8

2

16

Error

**Correct**

fun() returns 8. The expression becomes 8 * 2, which is 16.

**Question** **6****.** **What happens here?**

void fun() {  
printf("Hello");  
}  
int main() {  
fun();  
}

Compilation error because there is no return

Prints Hello

Prints 0

Undefined behavior

**Correct**

A void function can finish naturally without an explicit return statement.

**Question** **7****.** **What is the output?**

int fun(int a) {  
return a + 5;  
}  
int main() {  
int x = fun(10);  
int y = fun(x);  
printf("%d", y);  
}

15

20

25

10

**Incorrect**

First fun(10) returns 15. Then fun(15) returns 20. Wait: the correct result is 20.

Submit answers

# **6** **/** **7**

Retry quiz

One correction worth highlighting: in Question 7, the answer is **20**, not 25. Follow the returned values one call at a time.

## **How we'll proceed**

Don't rush into pointers and advanced C yet. First, I want you to become comfortable tracing functions.

After you answer, I'll identify exactly which concepts you understand and which ones need more explanation. Then we'll move to return types, `void`, multiple return statements, and eventually how `return` works in embedded C.

**My expectation:** Don't just tell me the output. Try explaining _why_ that output occurs. That's how you'll actually learn C.
