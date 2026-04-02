Welcome to the Renaissance-Experiments wiki!

[Requirements](Requirements)



0. We defined AST Node as a Protocol (explicit duck typing), with basic functionality and a back door: `get_original_node` to obtain the AST node as provided by the parser.
1. AST Nodes are read only and immutable
2. AST Nodes are navigable, so parent must be present (except for the ATU / top node) and children are always present (although it might be an empty list).  
3. 'semantic' functions must be provided that when given a code snippet will return the variables read or  written. Based on the output of these functions dependencies between code snippets are determined.
4. We enable syntax pattern matching and semantic filtering. 
In most cases, standard functions (as describe before) are enough, but we enable user specific filter functions that access the original AST. 
5. We collect multiple transformations, we are syntax aware - to handle shared text boundaries, and then in one step transform the code text.