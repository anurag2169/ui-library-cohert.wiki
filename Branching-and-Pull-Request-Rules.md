## Initial Setup
1. `git clone git@github.com:anurag2169/ui-library-cohert.git`
2. `cd ui-library-cohert`
3. `git fetch`
4. `git checkout -b develop origin/develop`
5. `git pull origin develop`

## Feature Branch 
1. `git checkout -b feat-1-swa origin/develop`
2. `git pull origin develop`
3. `Branch name should be feat-{issue no}-{first3LettersOfYourName} . For issue no check kanban board ticket (see image below for example)`

![image](https://github.com/user-attachments/assets/1694efee-a42c-485f-8d0d-5604c960ecb8)

## Pull Request
1. `Raise pull request(PR) against develop `
2. `Move ticket in review on board and share your PR link in ticket` 

## Example Commit Messages
1. `feat-3: Menubar > implementation`
2. `feat-3: Menubar > hover bug fix`

## Important Points
1. `Keep updating your local feat branch with origin/develop` - **`git pull origin develop`**
2. **`git pull origin develop`** `should be done before pushing code to remote/github` -- `This is necessary to avoid merge conflicts`


