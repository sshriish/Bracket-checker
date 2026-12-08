# Balanced Bracket / Code Checker

**Mini Project Report**

| | |
|---|---|
| **Student Name** | Shrish Sharan |
| **Roll No. / ID** | 2023BCSE07AED010 |
| **Course / Program** | Winter Break Training Program |
| **Project Type** | Academic project |
| **Language** | Python 3 |
| **Data Structure Used** | Stack (written from scratch) |

---
---

## 1. Aim

To build a menu-driven Python program that checks whether the brackets `()`, `[]` and `{}` in a piece of code or an expression are balanced, and that shows the **exact position of the error** when they are not.

## 2. Introduction

Every opening bracket in a program must have a matching closing bracket, in the right order. A single missing `)` or `}` can stop a program from compiling. Compilers and code editors check this all the time, and this project is a small version of that check.

The program reads the text typed by the user, matches the brackets using a **stack**, and reports one of these results:

- the brackets are balanced, or
- there is an error, along with the position where it happened.

## 3. Why a Stack?

Brackets follow the **Last In, First Out (LIFO)** rule: the bracket opened most recently must be the first one closed.

```
{ [ ( ) ] }
        ^ opened last, so it closes first
```

A stack works exactly this way. Items are added and removed only at the top, so the top of the stack is always the bracket that is waiting to be closed next.

| Approach | Works? | Reason |
|---|---|---|
| **Stack** | Yes | LIFO matches the nesting rule, and push/pop take constant time |
| Queue | No | FIFO would match the oldest bracket first, which is the wrong order |
| Counters | No | They miss wrong nesting, such as `{[(])}`, where every count ends at zero |
| List with searching | Partly | Slow and complicated. It would end up rebuilding a stack |

## 4. Requirements and How They Are Met

| Requirement | How the project meets it |
|---|---|
| Menu-driven, loops until Exit | A `while True` loop shows the menu until the user chooses option 6 |
| One structure coded by me | A `Stack` class with `push`, `pop`, `peek`, `is_empty`, `is_full`, `clear` and `display`, written without library stacks |
| At least 4 operations | Check expression, show stack, peek, clear stack, run test cases |
| Invalid choice | Any input other than 1 to 6 shows an error and the menu again |
| Empty structure | "Stack is empty" is shown when displaying or peeking an empty stack |
| Full structure | The stack holds at most 10 brackets. An 11th push reports "stack is full" |
| 5+ test cases | 7 test cases with expected output, including edge cases (see Section 8) |

## 5. Features (Menu Options)

```
===== Bracket Checker =====
1. Check an expression
2. Show stack
3. Peek top of stack
4. Clear stack
5. Run test cases
6. Exit
```

| Option | What it does |
|---|---|
| 1 | Takes text from the user and checks whether its brackets are balanced |
| 2 | Displays everything currently on the stack (bottom to top) |
| 3 | Shows the top item of the stack without removing it |
| 4 | Empties the stack |
| 5 | Runs 7 built-in test cases and shows PASS/FAIL for each |
| 6 | Exits the program |

## 6. How It Works (Algorithm)

Positions are counted over every character of the input, starting from 1.

1. Start with an empty stack.
2. Read the text one character at a time, from left to right.
3. **Opening bracket** `( [ {`: push it onto the stack together with its position. If the stack is full, report an overflow error.
4. **Closing bracket** `) ] }`:
   - If the stack is empty, report an **extra closing bracket**.
   - Otherwise pop the top item. If it is not the matching opener, report a **mismatch**.
5. **Any other character:** ignore it.
6. After the last character:
   - Stack empty: the text is **balanced**.
   - Stack not empty: the top bracket was **never closed**. Report the position that was saved with it.

### Why the position is saved on the stack
Each item is stored as a pair, such as `('(', 1)`. An unclosed bracket may only be found at the end of the text, so its position must be saved when it is pushed.

### Types of errors detected

| Error | When it is detected |
|---|---|
| Bracket never closed | At the end of the text, because the stack is not empty |
| Extra closing bracket | While reading, because a closer arrives and the stack is empty |
| Mismatched bracket | While reading, because the popped opener does not match the closer |
| Stack full | While reading, because a push fails at capacity |

## 7. Code Structure

| Part | Purpose |
|---|---|
| Constants (`MAX_SIZE`, `OPENING`, `CLOSING`, `PAIRS`) | Stack size limit and the bracket types. `PAIRS` maps each closer to its opener |
| `class Stack` | The hand-written stack with all its operations |
| `check_brackets(text, stack)` | Core logic: scans the text and returns the result message |
| `run_tests()` | Runs the test cases and compares actual output with expected output |
| `show_menu()` and `main()` | The menu and the main loop |

## 8. Test Cases

| # | Input | Type | Expected Output | Result |
|---|---|---|---|---|
| 1 | `(a+b)*[c-d]` | Normal | Balanced! All brackets match. | PASS |
| 2 | *(empty text)* | Edge case | Balanced! All brackets match. | PASS |
| 3 | `hello world` | Edge case (no brackets) | Balanced! All brackets match. | PASS |
| 4 | `((a+b)` | Unclosed bracket | Error: '(' at position 1 was never closed. | PASS |
| 5 | `a+b)` | Extra closer | Error: extra ')' at position 4 (nothing to match). | PASS |
| 6 | `{[(])}` | Wrong nesting | Error: ']' at position 4 does not match '(' from position 3. | PASS |
| 7 | `(` repeated 11 times | Stack full | Error: stack is full at '(' (position 11). | PASS |

**Result: 7 of 7 test cases passed.**

### Trace of Test 6: `{[(])}`

| Position | Character | Action | Stack (bottom to top) |
|---|---|---|---|
| 1 | `{` | push | `{` |
| 2 | `[` | push | `{ [` |
| 3 | `(` | push | `{ [ (` |
| 4 | `]` | pop gives `(`, but `]` needs `[`, so **mismatch** | stops here |

## 9. Sample Output

```
Enter your choice (1-6): 1
Type your code/expression: a+b)
Error: extra ')' at position 4 (nothing to match).

Enter your choice (1-6): 1
Type your code/expression: ((a+b)
Error: '(' at position 1 was never closed.

Enter your choice (1-6): 2
Stack (top is on the right):
  '(' at position 1

Enter your choice (1-6): 9
Invalid choice. Please enter a number from 1 to 6.
```

## 10. How to Run

**On your computer**
```
python bracket_checker.py
```

**On Google Colab**
1. Open a new notebook at colab.research.google.com.
2. Paste the code from `bracket_checker.py` into a cell and run it.
3. Type your menu choices in the box that appears below the cell.

## 11. Complexity

| | |
|---|---|
| **Time** | O(n), one pass through the text with constant work per character |
| **Space** | O(n) in general, limited to 10 items here by `MAX_SIZE` |

## 12. Limitations

- Brackets inside strings or comments, such as `print("(")`, are still counted.
- Only `()`, `[]` and `{}` are supported.
- Only the first error is reported.
- Positions are character counts on a single line, not line and column numbers.
- The stack capacity of 10 is deliberately small to demonstrate the "full" check.

## 13. Future Improvements

- Skip brackets that appear inside strings and comments.
- Show line and column numbers for multi-line code.
- Support reading code from a file.
- Report all errors in one run, not just the first.
- Add `<>` and other bracket types.

## 14. Conclusion

This project shows how a stack can solve a real problem: checking balanced brackets, which compilers and editors do every day. Writing the stack by hand made the push, pop and peek operations clear, and saving each bracket's position on the stack made precise error reporting possible. The program handles invalid menu choices, empty and full stack conditions, and passes all 7 test cases, including the edge cases.

## 15. Files in This Repository

| File | Description |
|---|---|
| `bracket_checker.py` | The complete program |
| `bracket_checker.ipynb` | Google Colab notebook version |
| `README.md` | This report |
