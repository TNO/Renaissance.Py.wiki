# Scenario: Independent of layout (whitespaces) 

# Scenario: Independent of comments 

Three cases
1. absent in pattern, present in code
2. present in pattern, absent in code
3. present in pattern, present in code, yet different content

# Scenario: Support of placeholders

* Placeholders are AST Nodes
* Support of explicit and implicit placeholders

# Scenario: Robustness for occurrence of implicit placeholders

* in strings, e.g. `"$X"`
* in comments, e.g., `/* $X */`.

# Scenario: Multiple occurrences of placeholders

* Equivalent AST nodes
* Access to all occurrences

# Scenario: Multiple assignments of placeholders

* E.g., in patterns like `$f($$before, $arg, $$after)`

# Legality of match-patterns

For exact matching, we currently accept all patterns.
In other words, no illegal `match` pattern exists.