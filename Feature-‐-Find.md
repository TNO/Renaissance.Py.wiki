# Scenario: Find by kind
  * Example, find if statements 
  * Nesting: A found match can contain another found match

# Scenario: kind of nodes
  * Support language agnostics kinds
    * Definition, statement, expression, ...
  * Support parser specific kinds
    * e.g. IASTIfStatement 
  * To be decided: support of kind patterns (like XPath)?

* Scenario: Find by AST Pattern matching
  * Example, find `if ($x == MAX) { $$stmts; }`
  * Nesting: A found match can contain another found match 

* Scenario: Find All

AST Pattern are found consecutive, i.e., the found matches do not overlap
  * Find "aa" in "aaa" has only one match
  * Find "aa" in "aaaa" has only two non-overlapping matches 