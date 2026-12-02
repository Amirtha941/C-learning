# **1. What does** `return` **mean?**

In simple words:

`return` **means: Give a result back to whoever called the function, and finish executing that function.**

Think of a calculator.

You ask the calculator:

`5 + 3`

The calculator calculates the answer and gives you `8`.

That act of giving the answer back is similar to `return` in programming.

# **2. Let's understand with a C program**

```
#include <stdio.h>

int add()
{
    int a = 5;
    int b = 3;

    return a + b;
}

int main()
{
    int result;

    result = add();

    printf("%d", result);

    return 0;
}
```

Output:

```
8
```

Let's understand what happens internally.

**Step-by-step execution**

1.  **main() starts**
    
    Execution begins here.
    
2.  **result = add();**
    
    `main()` calls the `add()` function.
    
3.  **add() executes**
    
    `a = 5`, `b = 3`, and calculates `a + b = 8`.
    
4.  **return a + b;**
    
    The value `8` is sent back to `main()`. The `add()` function finishes.
    
5.  **result = 8**
    
    Now `main()` continues executing.
    
6.  **printf("%d", result);**
    
    Prints `8`.
    

The important thing to understand:

`return a + b;` does two things:

1.  Sends the calculated value back to the caller.
    
2.  Terminates the current function.
    

# **3. What happens WITHOUT return?**

Consider this program:

```
#include <stdio.h>

int add()
{
    int a = 5;
    int b = 3;
}

int main()
{
    int result;

    result = add();

    printf("%d", result);

    return 0;
}
```

Here, we declared the function as `int add()`, but we didn't return anything.

What happens?

-   `add()` executes.
    
-   It calculates nothing to return.
    
-   It reaches the closing `}`.
    
-   The function ends.
    
-   Control goes back to `main()`.
    

**But there is no valid returned integer value.**

Because `add()` promises to return an `int`, reaching its end without returning a value causes undefined behavior if the caller uses the result.

You cannot reliably predict what `result` contains.

This is why the return type and return statement matter.

# **4. What if we use** `void` **instead of** `int`**?**

This is another important concept.

Compare these two functions:

**Example A: Function returns a value**

```
int add()
{
    return 10;
}
```

Here:

-   `int` means the function returns an integer.
    
-   `return 10` sends the integer 10 back.
    

**Example B: Function doesn't return a value**

```
void add()
{
    printf("Hello");
}
```

Here:

-   `void` means the function does not return a value.
    
-   It simply performs an operation.
    
-   When it reaches `}`, the function finishes automatically.
    

Calling it:

```
int main()
{
    add();

    return 0;
}
```

Output:

```
Hello
```

Notice that we didn't need `return` inside `add()` because it is a `void` function.

# **5. What is the difference between return and printf?**

This is where many beginners get confused.

```
int add()
{
    return 10;
}
```

This sends 10 back to the calling function. It does NOT print anything.

Whereas:

```
int add()
{
    printf("10");
    return 0;
}
```

This prints 10 on the screen, but sends 0 back to the calling function.

`return`

`printf()`

Sends a value to the caller

Displays text on the screen

Terminates the current function

Does not terminate the function

Can be used to pass results

Used for output

# **6. What does** `return 0` **in main() mean?**

You have probably seen this in almost every C program:

```
int main()
{
    printf("Hello");

    return 0;
}
```

Here, `main()` is also a function.

When `main()` returns 0, it tells the operating system:

**"My program finished successfully."**

Generally:

-   `return 0` → Successful execution.
    
-   Non-zero return → Usually indicates an error or abnormal condition, depending on the program's convention.
    

# **7. Test your understanding**

Try answering these questions without running the code.

**C return quiz**

4/4 answered

**Q****1****.** **What does return 10 do inside an int function?**

Prints 10

Sends 10 back to the caller

Stops the entire computer

**Correct**

return sends the value 10 back to whoever called the function.

**Q****2****.** **What happens when a void function reaches its closing } without return?**

Compilation always fails

It automatically finishes

It returns garbage

**Correct**

A void function can finish naturally without an explicit return statement.

**Q****3****.** **What is the output?**

int fun() {  
printf("Hello");  
return 5;  
}  
  
int main() {  
int x = fun();  
printf(" %d", x);  
}

5

Hello

Hello 5

**Correct**

printf inside fun prints Hello. return 5 sends 5 to main, which then prints it.

**Q****4****.** **Does return 10 print 10 on the screen?**

Yes

No

**Incorrect**

return passes a value to the caller. printf is responsible for displaying it.

Check answers

**Your score:** **3****/4**

Try again

**One concept I want you to remember:** A function is like a worker. You give it a task, it performs the task, and `return` is how it gives the result back to you. A function can also perform a task without giving a result (`void`).
