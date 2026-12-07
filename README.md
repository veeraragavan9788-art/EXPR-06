# EXP 6: AI-Assisted Programming and Debugging
# Name: INDHU V
# Reg Number: 212225040132

## 2\. AIM

To design effective prompts and use AI tools for AI-assisted programming and debugging by generating Python, C, and Java programs related to a project application. To identify and fix bugs, optimize code, analyze time and space complexity, generate unit test cases, and compare manual coding with AI-assisted coding to evaluate code quality, efficiency, and performance.

## 3\. Objectives

1. To understand the use of AI tools in programming.
2. To generate programs using Python, C, and Java.
3. To identify and correct programming errors using AI.
4. To optimize code for better performance and readability.
5. To analyze time and space complexity.
6. To generate and execute unit test cases.
7. To compare manual coding with AI-assisted coding.
8. To evaluate the quality of AI-generated programs.

## 4\. Introduction

AI-assisted programming is the process of using Artificial Intelligence tools to help programmers write, understand, test, and debug computer programs.

AI tools such as ChatGPT can generate code based on user instructions called prompts.

AI can help programmers in the following ways:

- Generate code in different programming languages.
- Find syntax and logical errors.
- Suggest better coding methods.
- Explain time and space complexity.
- Generate test cases.
- Improve code readability and quality.

## 5\. Tools and Technologies Required

| S.No | Tool | Purpose |
| --- | --- | --- |
| 1 | ChatGPT | Code generation and debugging |
| 2 | Python | Programming |
| 3 | C Compiler | Executing C programs |
| 4 | Java JDK | Executing Java programs |
| 5 | VS Code / IDE | Writing and testing code |

## 6\. Selected Application

Student Marks Calculator

The Student Marks Calculator is a simple application that calculates the total marks, average marks, and result of a student based on five subjects.

Main functionalities:

1. Store five subject marks.
2. Calculate total marks.
3. Calculate average marks.
4. Check whether the student passed or failed.
5. Display the final result.

## 7\. System Architecture Diagram

User Input

Five subject marks

AI-Assisted Program

Python / C / Java

Calculation Process

Total and Average

Result Checking

Average ≥ 40?

PASS

Average is 40 or above

FAIL

Average is below 40

## 8\. Exercise 1 – AI-Based Code Generation

### A. Python Program

Prompt:

Writing

Act as a Python programmer. Write a simple Python program to calculate the total and average marks of a student in five subjects. Display PASS if the average is 40 or above; otherwise display FAIL. Use simple code.

Program:

python

```python
marks = [80, 75, 90, 65, 85]

total = sum(marks)
average = total / len(marks)

print("Total Marks:", total)
print("Average:", average)

if average >= 40:
    print("Result: PASS")
else:
    print("Result: FAIL")
```

Output:

text

```text
Total Marks: 395
Average: 79.0
Result: PASS
```

### B. C Program

Prompt:

Writing

Act as a C programmer. Write a simple C program to calculate the total and average marks of five subjects. Display PASS if the average is 40 or above; otherwise display FAIL.

Program:

c

```c
#include <stdio.h>

int main() {
    int marks[5] = {80, 75, 90, 65, 85};
    int total = 0;
    float average;

    for(int i = 0; i < 5; i++) {
        total += marks[i];
    }

    average = total / 5.0;

    printf("Total Marks: %d\n", total);
    printf("Average: %.2f\n", average);

    if(average >= 40)
        printf("Result: PASS");
    else
        printf("Result: FAIL");

    return 0;
}
```

Output:

text

```text
Total Marks: 395
Average: 79.00
Result: PASS
```

### C. Java Program

Prompt:

Writing

Act as a Java programmer. Write a simple Java program to calculate the total and average marks of five subjects. Display PASS if the average is 40 or above; otherwise display FAIL.

Program:

java

```java
class StudentMarks {
    public static void main(String[] args) {

        int marks[] = {80, 75, 90, 65, 85};
        int total = 0;

        for(int i = 0; i < 5; i++) {
            total += marks[i];
        }

        double average = total / 5.0;

        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);

        if(average >= 40)
            System.out.println("Result: PASS");
        else
            System.out.println("Result: FAIL");
    }
}
```

Output:

text

```text
Total Marks: 395
Average: 79.0
Result: PASS
```

## 9\. Exercise 2 – Identify and Fix Bugs

Definition: Debugging is the process of finding and correcting errors in a computer program.

Prompt:

Writing

Check the following Python program. Identify the errors, explain why they occur, and provide the corrected program.

marks = \[80, 70, 90, 60, 50\] total = 0

for i in range(6): total = total + marks\[i\]

average = total / 5 print(average)

Buggy Code:

python

```python
marks = [80, 70, 90, 60, 50]
total = 0

for i in range(6):
    total += marks[i]

average = total / 5
print(average)
```

Identified Bugs:

1. The loop uses `range(6)` instead of `range(5)`.
2. Only five elements are available in the list.
3. The program tries to access a non-existing sixth element.
4. This causes an IndexError.

Corrected Code:

python

```python
marks = [80, 70, 90, 60, 50]
total = 0

for i in range(5):
    total += marks[i]

average = total / 5

print("Average:", average)
```

Output:

text

```text
Average: 70.0
```

### Bug Identification Flowchart

Start

Run the program

Check for errors

Use AI to identify the bug

Correct the program

Run and verify again

Correct Output

## 10\. Exercise 3 – Code Optimization

Definition: Code optimization is the process of improving a program to make it faster, simpler, and more efficient without changing its output.

Prompt:

Writing

Act as an experienced programmer. Optimize the given Python program for calculating student marks. Reduce unnecessary statements, improve readability, and explain the changes made.

Original Code:

python

```python
marks = [80, 70, 90, 60, 50]
total = 0

for i in range(5):
    total = total + marks[i]

average = total / 5
print(average)
```

Optimized Code:

python

```python
marks = [80, 70, 90, 60, 50]

total = sum(marks)
average = total / len(marks)

print("Total:", total)
print("Average:", average)
```

Output:

text

```text
Total: 350
Average: 70.0
```

Benefits of Optimization:

1. Reduces unnecessary statements.
2. Uses built-in Python functions.
3. Improves code readability.
4. Avoids manually specifying the number of elements.
5. Makes the program easier to maintain.

### Code Optimization Diagram

Original Program

Analyze the Code

Find Unnecessary Statements

Use Optimized Functions

Optimized Program

## 11\. Exercise 4 – Time and Space Complexity Analysis

Definition: Complexity analysis measures how much time and memory a program requires to execute.

### Time Complexity

Time complexity describes how the execution time increases when the input size increases.

### Space Complexity

Space complexity describes how much memory is required by a program.

Complexity Analysis of Student Marks Calculator:

| Operation | Time Complexity |
| --- | --- |
| Initialize marks | O(n) |
| Calculate total | O(n) |
| Calculate average | O(1) |
| Check result | O(1) |
| Display output | O(1) |
| Overall | O(n) |

Space Complexity:

- Marks array requires O(n) memory.
- Other variables require O(1) memory.
- Total space complexity is O(n).

### Complexity Diagram

Time complexity

# O(n)

Input processing

# O(1)

Average and result check

Overall complexity

# O(n)

The program processes each mark once.

## 12\. Exercise 5 – Generate Unit Test Cases

Definition: Unit testing is a software testing method used to check whether individual functions work correctly.

Prompt:

Writing

Act as a software testing engineer. Generate unit test cases for a student marks calculator. Test normal values, passing marks, failing marks, boundary values, and invalid marks. Include input and expected output.

### Unit Test Cases

Assumption: Each subject mark must be between 0 and 100. A student passes when the average is 40 or above.

| Test Case | Input | Expected Result |
| --- | --- | --- |
| TC01 | 80,75,90,65,85 | PASS |
| TC02 | 50,50,50,50,50 | PASS |
| TC03 | 20,30,25,35,30 | FAIL |
| TC04 | 40,40,40,40,40 | PASS |
| TC05 | 10,20,30,40,50 | FAIL |
| TC06 | 0,0,0,0,0 | FAIL |
| TC07 | 100,100,100,100,100 | PASS |
| TC08 | -5,50,60,70,80 | Invalid input |

### Python Unit Testing Program

python

```python
import unittest

def calculate_result(marks):
    if len(marks) != 5:
        raise ValueError("Enter five marks")

    if any(m < 0 or m > 100 for m in marks):
        raise ValueError("Invalid marks")

    average = sum(marks) / len(marks)
    return "PASS" if average >= 40 else "FAIL"


class TestStudentMarks(unittest.TestCase):

    def test_pass(self):
        self.assertEqual(
            calculate_result([80, 75, 90, 65, 85]),
            "PASS"
        )

    def test_fail(self):
        self.assertEqual(
            calculate_result([20, 30, 25, 35, 30]),
            "FAIL"
        )

    def test_boundary(self):
        self.assertEqual(
            calculate_result([40, 40, 40, 40, 40]),
            "PASS"
        )

    def test_invalid_marks(self):
        with self.assertRaises(ValueError):
            calculate_result([-5, 50, 60, 70, 80])


if __name__ == "__main__":
    unittest.main()
```

Expected Output:

text

```text
Ran 4 tests
OK
```

## 13\. Exercise 6 – Manual Coding vs AI-Assisted Coding

Definition: Manual coding means writing programs without AI assistance. AI-assisted coding means using AI tools to generate, debug, and optimize programs.

### Comparison Table

| Factors | Manual Coding | AI-Assisted Coding |
| --- | --- | --- |
| Code generation | Written manually | Generated using AI |
| Development time | More time | Less initial time |
| Bug identification | Manual checking | AI-assisted checking |
| Code optimization | Done by programmer | AI suggests improvements |
| Testing | Prepared manually | AI generates test cases |
| Learning | Improves coding practice | Helps understand coding concepts |
| Accuracy | Depends on programmer | Requires verification |

### Manual vs AI-Assisted Coding Diagram

Manual Coding

Programmer writes code

Manual debugging

Manual testing

Final Code

AI-Assisted Coding

Give prompt to AI

AI generates code

AI debugging and testing

Verified Code

## 14\. Exercise 7 – Code Quality Analysis

Definition: Code quality analysis is the process of evaluating a program based on readability, correctness, efficiency, maintainability, and reliability.

| Quality Factor | Python | C | Java |
| --- | --- | --- | --- |
| Readability | High | Moderate | High |
| Code length | Short | Moderate | Longer |
| Execution | Interpreted | Compiled | JVM-based |
| Memory management | Automatic | Programmer-managed | Automatic |
| Error handling | Easy | Manual checks | Exception handling |
| Maintainability | High | Moderate | High |

Observations:

1. Python requires fewer lines of code.
2. C provides direct memory management.
3. Java supports object-oriented programming.
4. AI can generate code in all three languages.
5. All generated programs should be tested before use.

## 15\. AI-Assisted Programming Workflow

1\. Problem Identification

Select the programming task

2\. Prompt Design

Give instructions to AI

3\. Code Generation

Generate Python, C and Java code

4\. Debugging and Optimization

Identify errors and improve code

5\. Complexity Analysis

Analyze time and memory requirements

6\. Unit Testing

Check different test cases

7\. Final Code Quality Analysis

## 16\. Exercise 8 – API Integration and Actionable Insights

Definition: API (Application Programming Interface) allows two software applications to communicate and exchange information.

AI tools can help programmers connect applications with external APIs and process the received data.

Example: A Student Marks Calculator can be extended to send student marks to a college result-management API.

Prompt:

Writing

Act as a Python developer. Explain how to integrate a Student Marks Calculator with a REST API. Show how to send student name, total marks, and average marks using a POST request. Include simple Python code, error handling, and explain the API response. Use a placeholder API URL.

Sample Python API Integration:

python

```python
import requests

url = "https://example.com/api/results"

data = {
    "name": "Student",
    "total": 395,
    "average": 79.0
}

response = requests.post(url, json=data)

if response.status_code == 200:
    print("Data submitted successfully")
else:
    print("API Error:", response.status_code)
```

Note: This is an illustrative example. A working integration requires a real API endpoint and its authentication requirements.

API Integration Diagram

Student Marks Calculator

Python Requests Library

REST API Request (POST)

College Server

API Response and Status

Actionable Insights:

1. AI can help identify programming errors.
2. AI can suggest better coding methods.
3. AI can help connect applications using APIs.
4. AI can generate test cases to improve reliability.
5. Programmers should verify AI-generated code and API responses.

## 17\. Overall Comparison of Python, C and Java

| Feature | Python | C | Java |
| --- | --- | --- | --- |
| Syntax | Simple | Moderate | Moderate |
| Development | Fast | Requires more coding | Requires more coding |
| Memory management | Automatic | Manual | Automatic |
| Code readability | High | Moderate | High |
| Best use | AI and data processing | System programming | Application development |

## 18\. Advantages of AI-Assisted Programming

1. Saves development time.
2. Reduces repetitive coding work.
3. Helps identify programming errors.
4. Provides code optimization suggestions.
5. Generates unit test cases.
6. Helps beginners understand programming concepts.
7. Supports multiple programming languages.

## 19\. Limitations of AI-Assisted Programming

1. AI may generate incorrect code.
2. Generated programs may contain logical errors.
3. AI may suggest outdated programming methods.
4. AI-generated code requires testing.
5. Programmers must understand the code before using it.
6. Sensitive information and API keys should not be shared with AI tools.

## 20\. Result

The experiment was successfully performed using AI-assisted programming and debugging techniques. Programs were generated in Python, C, and Java for the Student Marks Calculator application. Bugs were identified and corrected, code was optimized, time and space complexity were analyzed, and unit test cases were generated. Manual coding and AI-assisted coding were also compared based on code quality, readability, efficiency, and performance.

