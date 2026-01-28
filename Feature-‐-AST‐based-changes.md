# Scenario: Identical changes

The behaviour of identical changes should be configurable.
* Replacing an AST node with the same text twice could result in an error, a warning, or nothing at all.
* Append, prepend and around can be configured as [idempotent](https://en.wikipedia.org/wiki/Idempotence) or not.
In other words, applying append, prepend and around with the same text twice could result in the text be insert once, with/without warning, or twice, depending on the configuration.

Discussion
* Do we really want this or does it just enable "bad" transformations?
  We can always add it when needed!
* What should be the default? Replace twice with same text a warning, but append, prepend, and around not idempotent?

# Scenario: Contained changes

<img width="330" height="178" alt="image" src="https://github.com/user-attachments/assets/98ae3cb8-cc16-40ee-8f79-6c5f3e27b281" />

Larger changes hide smaller ones

BDD keyword | step description
-- | --
Given | a   programming language
and | a   source file written in that programming language
and | an AST   extracted from that source file without errors
and | a node   of that AST
and | a   sequence of descendant nodes of that node
When | that   node is replaced by a text
and | Rewrites,   i.e., append, prepend, around, and replace, are performed on that sequence of   descendant nodes
Then | in the   modified source file that node is replaced by the given text and all rewrites   on that sequence of descendant nodes are not performed / hidden



# Scenario: Overlapping changes

Changes cannot overlap

BDD keyword | step description
-- | --
Given 	| a programming language
and	| a source file written in that programming language
and	| an AST extracted from that source file without errors
and	| two sequences of nodes of that AST that partly overlap
When 	| both sequences are replaced with a string
Then 	| an error with the text "overlapping changes are forbidden" is produced   

Discussion: 
* When both sequences are removed, i.e., replaced by the empty string, do we want to accept that specific case?
* When overlapping changes occur as contained changes, i.e., they are not performed/hidden, should we produce an error, a warning, or do nothing?

# Scenario: Combination of prepend and around

Three cases
1. on the same node
2. on a node and a descendant of that node
3. on unrelated nodes

## Case 1
Prepend before around

## Case 2
* Around of node always before prepend of descendant of that node
* Prepend of node always before around of descendant of that node

## Case 3
No interaction possible, so nothing to specify

# Scenario: Combination of append and around

Three cases
1. on the same node
2. on a node and a descendant of that node
3. on unrelated nodes

## Case 1
Append after around

## Case 2
* Around of node always after append of descendant of that node
* Append of node always after around of descendant of that node

## Case 3
No interaction possible, so nothing to specify

# Scenario: Combination of multiple prepends

Three cases
1. on the same node
2. on a node and a descendant of that node
3. on unrelated nodes

## Case 2

<img width="241" height="158" alt="image" src="https://github.com/user-attachments/assets/a8370ba2-ec73-4664-b50a-073f236f4200" />

BDD keyword | step description
-- | --
Given 	| a programming language
and	| a source file written in that programming language
and	| a string not contained in that source file
and	| an AST extracted from that source file without errors
and	| a node of that AST
and	| a descendant of that node
When 	| that node is prepended by a concatenation of that string with "node"
and	| that descendant is prepended by a concatenation of that string with "descendant"
Then 	| in the modified source file the concatenation of that string with "node" occurs before the concatenation of that string with "descendant"  

Discussion:
* Alternative for then step: In the transformed source file the concatenation prepended before that node occurs before the concatenation prepended before that descendant

# Scenario: Combination of multiple appends

Three cases
1. on the same node
2. on a node and a descendant of that node
3. on unrelated nodes

## Case 2

BDD keyword | step description
-- | --
Given 	| a programming language
and	| a source file written in that programming language
and	| a string not contained in that source file
and	| an AST extracted from that source file without errors
and	| a node of that AST
and	| a descendant of that node
When 	| that node is append by a concatenation of that string with "node"
and	| that descendant is appended by a concatenation of that string with "descendant"
Then 	| in the modified source file the concatenation of that string with "node" occurs after the concatenation of that string with "descendant"  

# Scenario: Combination of multiple arounds

Three cases
1. on the same node
2. on a node and a descendant of that node
3. on unrelated nodes

## Case 2

### Example
Given the addition `a + b` and two changes
1. the variable `a` should be wrapped in a call to `abs`, i.e., surrounded by `abs(` and `)`
2. the addition should be wrapped in a call to `exp`, i.e., surrounded by `exp(` and `)`

Note that both the variable `a` and the addition start at the same position in the source code. 

The expected output is `exp(abs(a) + b)` and NOT `abs(exp(a) + b)`.

# Scenario: Combination of append and prepend on consecutive nodes

<img width="288" height="92" alt="image" src="https://github.com/user-attachments/assets/ac7de9f6-b58a-46a1-b24b-9c7b7ee0feb9" />

BDD keyword | step description
-- | --
 Given 	| a programming language
and	| a source file written in that programming language
and	| a string not contained in that source file
and	| an AST extracted from that source file without errors
and	| two consecutive nodes of that AST
When 	| the first node is append by a concatenation of that string with "node"
and	| the second node is prepended by a concatenation of that string with "descendant"
Then 	| in the modified source file the concatenation of that string with "node" occurs before the concatenation of that string with "descendant"

### Example
Given the two statements in C++ `i++;++j;` and two changes
1. Append to each statement of a postfix increment operator, the comment `/* postfix increment */`
2. Prepend to each statement of a prefix increment operator, the comment `/* prefix increment */`

Note that the statement `i++;` ends and the statement `++j;` starts at the same position in the source code.

The expected output is `i++;/* postfix increment *//* prefix increment */++j;` and NOT `i++;/* prefix increment *//* postfix increment */++j;`.
 
