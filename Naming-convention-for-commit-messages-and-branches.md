# How to name a commit?

1. commit, that fixes something in tests (broken test for example), should starts with `chore: ` and followed by clear description of what this commit does.

**Good** commit message: `chore: test_managing_community is disabled`

2. commit, that delivers new test, should starts with `test: ` and followed by name of test being added

**Good** commit message: `test: test_delete_all_accounts implemented`

3. commit, that is related to ci, should starts with `ci: ` and followed by clear description of what the commit does

**Good** commit message: `chore: ci: set short build name and better description`

# How to name a branch?

1. a branch with test, should be named as `test/ ` followed by a test name

2. a branch with some fixes should be named as `chore/ ` followed with a brief content what is being done there