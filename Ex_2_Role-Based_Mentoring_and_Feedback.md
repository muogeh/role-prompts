## Objective: Use role-based prompts for personalized feedback.

## 1* Ask the model to act as a coding mentor.

## 2* Provide a simple piece of code (e.g., a Python function with a bug).

def reverse_text(text):
    cleaned = text.strip()
    return cleaned = cleaned[::-1]


## 3* Prompt the model: "Act as a mentor reviewing this code. Provide corrections and explain improvements."

Assign a model as a coding mentor.
Provide Code (with a bug)
def reverse_text(text):
    cleaned = text.strip()
    return cleaned = cleaned[::-1]

 As a coding mentor reviewing this code. Providing corrections and explain improvements.

Corrected Code
def reverse_text(text):
    cleaned = text.strip()
    return cleaned[::-1]

Explanation of Improvements

Fixed Syntax Error return should only return a value, not perform assignment.
Now the function correctly returns the reversed string.Cleaner Logic
The variable cleaned removes extra spaces.
[::-1] properly reverses the string using slicing.

## 4* Review the response and see if the mentor role changes the feedback style.
Check if the response is supportive,encouraging clear in explaining the mistake
focused on teaching, not just correcting.If it explains why the error happened and suggests improvements,yes the role influenced the feedback style

