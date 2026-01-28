# Scenario: file encoding
 
The encoding of a file should never be changed

# Scenario: meta data

The meta data of a file or directory is only allowed to change when an actual change happened
* Analysis or a match (with a failing filter) are NOT enough
* An identity transformation, like a node replaced by itself, should NOT be considered a change!

Discussion:
* Do we really want to check for identity transformations?
  It adds complexity that a "good" transformation probably doesn't need! 