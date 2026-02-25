# Objective: Use role-based prompts for personalized feedback.

## Ask the model to act as a coding mentor.

### Provide a simple piece of code (e.g., a Python function with a bug).

```py
    def add_numbers(a, b):
    return a - b
```

### Prompt the model: "Act as a mentor reviewing this code. Provide corrections and explain improvements."

This creates a logic mismatch between:

> The function name (suggests addition)

> The actual operation (subtraction)

Even though the code runs without error, the behavior is incorrect based on the name.

### Correction

If the goal is to add numbers, change it to:

```py
def add_numbers(a, b):
    return a + b
```
Now the function name and behavior match.

Mentor Advice: Why This Matters

Function names should reflect what they do.
Clear naming prevents confusion later.

Bugs are not always syntax errors.
Sometimes the code runs perfectly but produces the wrong result. These are called logic errors.
```py

Always test your function:

print(add_numbers(5, 3))  # Expected output: 8
```
### Improvements

If you want to make it safer, you could ensure inputs are numbers:

```py
def add_numbers(a, b):
    if not isinstance(a, (int, float)) or not isinstance(b, (int, float)):
        raise TypeError("Both inputs must be numbers.")
    return a + b
```
This prevents unexpected behavior if someone passes a string.

## Review the response and check if the role influences feedback style.

The response was;

> Supportive

> Encouraging

> Non-judgmental

The response didn’t just fix the code. It explained:

> Why the bug exists (logic mismatch)

> What type of bug it is (logic error)

> Why naming matters

> How to test it.