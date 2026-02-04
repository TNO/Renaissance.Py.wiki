# Scenario: Find by kind
  * Example, find if statements 
  * Nesting: A found match can contain another found match

# Scenario: kind of nodes
  * Support language agnostics kinds
    * Definition, statement, expression, ...
  * Support parser specific kinds
    * e.g. IASTIfStatement 
  * To be decided: support of kind patterns (like XPath)?

# Scenario: Find by AST Pattern matching
  * Example, find `if ($x == MAX) { $$stmts; }`
  * Nesting: A found match can contain another found match 

# Scenario: Find All

AST Pattern are found consecutive, i.e., the found matches do not overlap
  * Find "aa" in "aaa" has only one match
  * Find "aa" in "aaaa" has only two non-overlapping matches 

# Scenario: Find sequence

When searching for a sequence, we are not looking for sequences of exactly that length only,
we are looking for all (sub)sequences that match the sequence.

So the sequence of arguments `0,3` is found in `f(0,3)`, `g(0,3,1)`, `h(1,0,3)`, and even twice in `k(0,3,0,3)`.

# Scenario: Illegal sequence patterns

As we are already looking for (sub)sequences, starting or ending a `find` pattern with multi placeholders is considered an error.

Discussion:
Do we want exceptions for
* Expressing constraints, like `$$args, $$args` to find cases like above, e.g., `0,3,0,3`?
  * Do we want `$$args, $$args` to find empty sequences, e.g., in a function call without arguments, like `f()`?
  * Is it acceptable to require `$arg, $$after, $arg, $$after`? I.e., starting with multi placeholder is an error and ending with multi placeholder is an error unless it is a back reference (in this pattern) 
* Using back references in chained finds, in other words allow assigned multi placeholders that already have a value from an earlier find/match?

 

