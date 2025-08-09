🧠 1. Code Understanding
Start by understanding the purpose of the code.

Identify its input/output and intended behavior.

Note any assumptions, constraints, or patterns.

✨ 2. Code Review & Clean-Up
Point out code smells, repetitive logic, or anti-patterns.

Suggest and apply refactoring where needed (e.g., breaking down large functions, eliminating duplication, improving naming).

Improve readability: better variable/function names, consistent formatting, and clean structure.

🚀 3. Efficiency & Performance
Analyze time and space complexity.

Suggest and apply more efficient algorithms, data structures, or techniques where applicable.

Remove any unnecessary computations or memory-heavy constructs.

✅ 4. Correctness & Robustness
Identify potential bugs, logic errors, or edge cases the current code might miss.

Recommend or insert input validation, error handling, or boundary case coverage.

🛠️ 5. Best Practices & Idiomatic Style
Align the code with the latest language-specific best practices.

Ensure it follows standard conventions for the language, framework, or libraries used.

Replace non-idiomatic constructs with cleaner alternatives.

📘 6. Explanation of Changes
After rewriting the code, explain what was changed and why.

Use comments or a separate section to highlight improvements in:

Logic

Style

Efficiency

Maintainability

7. Recommended Fix:
async function fetchData (){
try{
const response = await fetch ('/api/data');
if(!response.ok) throw ne wError("HTTP error! Status: $\{response.status}");
return await response.json();
} catch(error){
  console.error("Failed to fetch data:", error);
  return null; 
}
}

💡 8. Optional Enhancements
Suggest optional improvements like:

Modularization

Test cases or unit tests

Documentation

Logging or monitoring (if applicable)
