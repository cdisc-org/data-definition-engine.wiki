# Working with a GitHub Repository

It is important that all developers contributing to a repository follow similar processes.

This page will use command-line Git.  Another page will be created to demonstrate using extensions in VS Code to simplify the process.

## Best Practices

1. Install git in your environment.  MacOS:

```BASH
% brew install git
```

2. Clone the repository:

```BASH
% git clone https://github.com/cdisc-org/data-definition-engine.git
```

When ready to make changes, add features, start developing in the repository, it is important to create a new local branch in which to introduce changes/edits.

3. Create a new local branch:

```BASH
% git checkout -b <my-new-feature>
```
Use a descriptive name for your branch so others can identify the intention of the change.

4. View status of changes in your local branch.

Once changes have been saved in your local branch, you can view the list of files that have been changed since the last commit or creation of the branch.

```BASH
% git status
```

A list of changed (unstaged) files will be displayed.

```
% git status
On branch my-new-feature
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/soa_builder/web/app.py
        modified:   src/soa_builder/web/migrate_database.py
        modified:   src/soa_builder/web/templates/edit.html

no changes added to commit (use "git add" and/or "git commit -a")

5. Stage local files in preparation for commit to your local branch

```BASH
% git add <file>
```

If you are ready to stage all files with changes:

```BASH
% git add --all
```

All changes are stored and ready for commit

6. Commit the staged files to your local branch:

```BASH
% git commit -m "<your descriptive message here>" <file>
```

Commit all staged files with the same message by omitting individual file names:

```BASH
% git commit -m "<your descriptive message here>"
```

Now if you check the status:

```BASH
% git status
On branch my-new-feature
Your branch is up to date with 'origin'.

nothing to commit, working tree clean
```

All of the changed files are now committed to your _local_ branch.

These changes can now be _Pushed_ to the GitHub repository.

7. Synchronize changes with the GitHUb repository (this _pushes_ your branch and changes to GitHub):

```BASH
% git push origin {branch_name}
```

You may be prompted for a location to which to push the local branch.

## Pull Requests

The repository should be configured to enforce creation of a **Pull Request** before changes can be **Merged** with another branch, i.e., **main**.

Another Wiki will be created to describe the process of creating a **Pull Request** in GitHub.

