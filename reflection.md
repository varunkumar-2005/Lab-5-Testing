# Reflection

## 1. Which issues were the easiest to fix, and which were the hardest? Why?
The easiest issues to fix were **formatting and naming convention errors**, since they only needed style adjustments.  
The hardest were **exception handling and input validation** because they required logical corrections and code restructuring.

---

## 2. Did the static analysis tools report any false positives? If so, describe one example.
Yes, a **false positive** was reported for the **global variable usage**.  
It was necessary in this context to maintain shared inventory data across multiple functions, so it was not an actual issue.

---

## 3. How would you integrate static analysis tools into your actual software development workflow?
Static analysis tools can be **integrated into the CI/CD pipeline** to automatically analyze code on every commit.  
They can also be **run locally before pushing changes** to ensure quality and consistency.

---

## 4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?
The code became **cleaner, more consistent, and easier to read**.  
It now follows **PEP-8 standards** and includes better **error handling**, improving **robustness and maintainability**.
