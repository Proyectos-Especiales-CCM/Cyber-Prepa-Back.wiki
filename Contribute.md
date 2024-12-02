# Create a new branch

Change \<branch-name> to the name of the branch you want to create.

```bash
git checkout -b <branch-name>
```

Please follow the following naming convention for your branches so the github actions can work properly and label the pull requests accordingly.

`feature/user-authentication` **or**
`feat/chat-groups`

![feature label](https://img.shields.io/badge/feature-4FB916?style=for-the-badge)

`bug/fix-header-styling` **or**
`hotfix/security-patch` **or**
`fix/fix-login-redirect`

![bug label](https://img.shields.io/badge/bug-FF0000?style=for-the-badge)

`docs/update-readme` **or** `documentation/add-documentation` **or** `doc/add-new-guide`

![docs label](https://img.shields.io/badge/docs-0075CA?style=for-the-badge)

`style/update-styles` **or** `frontend/add-styles` **or** `ui/add-new-component` **or** `ux/add-new-animation`

![frontend label](https://img.shields.io/badge/frontend-D93F0B?style=for-the-badge)

`enhancement/add-new-feature` **or** `enhance/improve-feature`

![enhancement label](https://img.shields.io/badge/enhancement-A2EEEF?style=for-the-badge)

If already working on a remote branch, you can pull the latest changes from it and create your local branch.

```bash
git checkout -b <branch-name> origin/<branch-name>
```

This naming convention will help us keep track of the changes and the status of the project. But also, IDEs like VSCode will gather together branches with the same prefix, just like a folder structure.

![Visual Studio Code branches view example  ](images/branches_view_vs_code.png)

# To commit and push your changes

Add your changes to the staging area, commit them with a meaningful message (try to relate your commits to an issue) and push them to the repo.

```bash
git add .
git commit -m "your message"
git push origin <branch-name>
```

- To address an issue on your commit message, use the following syntax.

```bash
git commit -m "partial progress on issue #<issue-number>"
```

- To close an issue on your commit message, use the following syntax.
  - Reserved words are: close, closes, closed, fix, fixes, fixed, resolve, resolves, resolved

```bash
git commit -m "<reserved-word> #<issue-number>"
```

# Please create a pull request

Then go to the repo and create a pull request, but wait for at least two reviews before merging your branch to the main branch.

# Be creative and share ideas :smile:

If you have a request or believe something can be improved, feel free to open an issue and discuss it with the team. The project is still in its early stages, so we're open to any suggestions.
