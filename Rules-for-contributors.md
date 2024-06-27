# Workflow 
* get assigned an issue
* create a branch from the issue
* code it, create a pull request
* at least 1 positive review is needed
* when the PR is accepted, the reviewer merges it, closes the issue and deletes the branch.

***

# Branch rules
No commiting to `main`. All changes should be made via a PR from a target branch to main.

## Branch naming convention

Each branch should have a number that correlates to a task (from the "Projects" tab) and to an issue (tasks are converted to issues). This number should be followed by a short description, about 3 to 5 words. For example:
`12-tabs-pet-page`

The commit message should start with `#[branch-number]`. This way the commit is linked by GH to the right issue.