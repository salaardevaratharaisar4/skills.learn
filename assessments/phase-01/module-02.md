# Phase 01 — Module 02 Assessment Record
## Introduction to Programming Languages

**Date completed:** 2026-12-10  
**Status:** Completed  
**Learner level:** Beginner

## Learning objectives covered
- Explain what programming languages are and why translation/runtime support is needed.
- Distinguish low-level and high-level languages.
- Identify machine language, assembly language and high-level languages.
- Explain the role of an assembler.
- Describe compiler and interpreter/runtime execution at an introductory level.
- Describe a simplified program execution pipeline.
- Write basic Python programs using print(), variables, arithmetic, input() and int().

## Knowledge checks

### Question 01 — C program execution
**Question:** Which statement correctly describes how a typical C program is executed?
- A. A compiler translates source code into machine code before execution.
- B. CPU directly understands C source.
- C. C code must always be interpreted line by line.
- D. C programs don't need translation.

**Learner answer:** A  
**Result:** Correct (1/1).  
**Feedback:** C is commonly called a compiled language because a compiler translates its source code into machine code, which the processor can execute. The learner's explanation was directionally correct; wording was refined.

### Question 02 — Closest to hardware
**Question:** Which language is closest to hardware?
- A. Python
- B. Machine language
- C. Java
- D. JavaScript

**Learner answer:** B  
**Result:** Correct (1/1).  
**Feedback:** Machine language consists of binary instructions; assembly uses mnemonics; high-level languages include Python and Java.

### Question 03 — Assembler
**Question:** What is the primary purpose of an assembler?
- A. Convert assembly language into machine code.
- B. Convert Python into Java.
- C. Execute programs directly on CPU.
- D. Convert machine code into English.

**Learner answer:** A  
**Result:** Correct (1/1).  
**Feedback:** An assembler translates assembly-language mnemonics into machine code.

### Question 04 — Compiler vs interpreter
**Question:** What is the main difference between a compiler and an interpreter?
- A. A compiler translates source code before execution, while an interpreter/runtime processes instructions during execution.
- B. A compiler is hardware, while an interpreter is software.
- C. Both always execute source code directly without translation.
- D. An interpreter converts every program into a permanent executable file.

**Learner answer:** A  
**Result:** Correct (1/1).  
**Feedback:** The simplified distinction was explained, with the qualification that implementation details matter. CPython compiles source to bytecode and its virtual machine executes that bytecode.

### Question 05 — CPU execution
**Question:** What happens after a program's machine instructions are loaded and ready for execution?
- A. The CPU executes the instructions.
- B. The keyboard executes the instructions.
- C. The monitor translates the instructions.
- D. The source code automatically deletes itself.

**Learner answer:** A  
**Result:** Correct (1/1).  
**Feedback:** The CPU fetches, decodes and executes machine instructions.

**Knowledge-check score: 5/5 (100%).**

## Practical exercises

### Practical Exercise 01 — Printing and arithmetic
**Task:** Print a name; print a welcome message; calculate and print 25 + 15 and 100 - 35.

**Learner submission:**
    print("salaar")
    print("Welcome to programming")
    print(25+15)
    print(100-35)

**Result:** Correct (4/4).  
**Expected output:** salaar; Welcome to programming; 40; 65.  
**Feedback:** Correct print() syntax, strings and arithmetic expressions.

### Practical Exercise 02 — Variables
**Task:** Store 50 in a and 30 in b; print their sum and product.

**Learner submission:**
    a=50
    b=30
    print(a+b)
    print(a*b)

**Result:** Correct (4/4).  
**Expected output:** 80 and 1500.  
**Feedback:** Correct assignment and use of + and * operators.

### Practical Exercise 03 — User input
**Task:** Ask for a name, store it in a variable and print a greeting.

**Learner submission:**
    name=input("Enter your name:")
    print("Hello ",name)

**Result:** Correct (4/4).  
**Feedback:** Correct use of input() and print(). An optional cleaner version was shown: name = input("Enter your name: ") followed by print("Hello", name). The submitted version may display an extra space because the string already ends with a space and print() separates arguments.

### Practical Exercise 04 — Simple calculator
**Task:** Accept two numbers, convert them to integers, and print sum, difference and product.

**Learner submission:**
    a=int(input("enter number 1:"))
    b=int(input("enter number 2:"))
    print(a+b)
    print(a-b)
    print(a*b)
    print(a/b)

**Result:** Correct (5/5, including the extra division operation).  
**Feedback:** Correct use of input(), int(), arithmetic and output. Explained that / performs normal division, // performs floor division, and division by zero raises ZeroDivisionError.

**Practical score: 17/17.**

## Final assessment

### Question 01 — High-level language
**Question:** Which of the following is a high-level programming language?
- A. Machine language
- B. Assembly language
- C. Python
- D. Binary language

**Learner answer:** C  
**Result:** Correct (1/1). Python is a high-level language.

### Question 02 — Executing instructions
**Question:** Which component is responsible for executing machine instructions?
- A. RAM
- B. CPU
- C. Keyboard
- D. Monitor

**Learner answer:** B  
**Result:** Correct (1/1). The CPU executes machine instructions.

### Question 03 — input()
**Question:** What does the input() function do in Python?
- A. Displays output on the screen.
- B. Performs mathematical calculations.
- C. Accepts input from the user.
- D. Converts Python into machine code.

**Learner answer:** C  
**Result:** Correct (1/1). input() accepts user input and returns it as a string.

### Question 04 — Operator precedence
**Question:** What is the output of this Python program?
    a = 10
    b = 5
    print(a * b + 2)
- A. 52
- B. 70
- C. 60
- D. 17

**Learner answer:** A  
**Result:** Correct (1/1). Multiplication is evaluated first: 10 × 5 = 50, then 50 + 2 = 52.

### Question 05 — Integer conversion
**Question:** Which Python function converts a numeric string into an integer?
- A. print()
- B. input()
- C. int()
- D. str()

**Learner answer:** C  
**Result:** Correct (1/1). int() converts numeric text such as "25" into integer 25.

**Final-assessment score: 5/5 (100%).**

## Overall result

| Component | Score |
|---|---:|
| Knowledge checks | 5/5 |
| Practical exercises | 17/17 |
| Final assessment | 5/5 |
| **Total** | **27/27 (100%)** |

## Strengths demonstrated
- Correct identification of machine, assembly and high-level languages.
- Correct understanding of compiler, assembler and CPU roles at the introductory level.
- Correct Python syntax for output, variables, arithmetic and user input.
- Correct integer conversion and operator precedence.

## Revision points
- input() returns a string; convert numeric input with int() when integer arithmetic is required.
- / is normal division and can produce a floating-point result; // is floor division.
- Division by zero raises ZeroDivisionError.
- In Python, multiplication is evaluated before addition.

## Completion decision
**Module 02: Completed.** The learner passed all knowledge checks, practical exercises and the final assessment.

**Next module:** Phase 01 — Module 03.
