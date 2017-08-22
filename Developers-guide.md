### Commit guide
#### Commit message prefix
All commit messages must contain a prefix covered in brackets. The following prefixes are valid:

`[new]` - for creating a new branch or copying an existing one

`[del]` - for deleting a branch that is no longer necessary

`[mod]` - for creating a modification in the code

`[fix]` - for fixing an issue in the code

`[mer]` - for merging another branch into the current one

#### Commit message postfix
Message of commits related to an existing issue (preferably most of the commits) should contain the ID of the related issue as a postfix covered in parenthesis.

##### A fully valid commit message should look like the following:
`[something] i did something on this issue (TN-123)`