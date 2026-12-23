# Basic Git Commands

Git is a distributed version-control system used to track changes in software projects. It allows developers to save different versions of their work, collaborate with others, and return to earlier versions when necessary. Git works by recording changes in commits, which create a history of the project.

## Checking Project Status

The `git status` command shows the current state of the working directory. It tells you which branch you are using and whether files have been modified, added, or deleted.

```bash
git status
```

Running this command regularly helps prevent accidental commits and shows which files still need to be staged.

## Staging Changes

Before committing changes, Git requires you to stage the files that should be included. The `git add` command moves changes into the staging area.

```bash
git add docs/basic-commands.md
```

To stage all changed files in the current directory, you can use:

```bash
git add .
```

It is important to check the staged files with `git status` before committing.

## Creating Commits

A commit is a saved snapshot of the staged changes. Each commit should have a short and meaningful message that explains what was changed.

```bash
git commit -m "Add basic Git commands page"
```

Good commit messages make the project history easier for team members to understand. For example, messages such as `Fix spelling mistake` or `Add installation instructions` are clearer than messages such as `Update files`.

## Viewing Project History

The `git log` command displays the history of commits in the repository. The `--oneline` option shows each commit on one line.

```bash
git log --oneline
```

This command is useful for checking whether your commit was created successfully and for seeing the work completed by other contributors.

## Reviewing Changes

The `git diff` command displays changes that have been made but not yet staged.

```bash
git diff
```

To view changes that have already been staged, use:

```bash
git diff --staged
```

Reviewing differences before committing helps identify spelling mistakes, accidental changes, or missing content.

## Copying a Repository

The `git clone` command downloads an existing repository from GitHub to your computer.

```bash
git clone https://github.com/username/project-name.git
```

After cloning, move into the project directory:

```bash
cd project-name
```

## Updating Your Local Copy

The `git pull` command downloads the latest changes from the remote repository and updates your local files.

```bash
git pull origin main
```

Before starting new work, contributors should usually update their local `main` branch so that they are working with the latest version of the project.

## A Simple Git Workflow

A basic workflow for making a change is:

```bash
git status
git diff
git add docs/basic-commands.md
git commit -m "Update basic Git commands page"
git log --oneline
```

The main steps are to check the project, review the changes, stage the correct files, create a meaningful commit, and confirm the commit in the project history. Following this workflow keeps changes organized and makes collaboration easier.
## A Simple Daily Workflow

A good Git workflow starts by checking the current status of the project.

The `git diff` command helps you review the changes before committing them.

After reviewing the changes, stage the file you want to save.

Create a commit with a clear message that explains what you changed.

Finally, use `git log --oneline` to confirm that the commit was created.

### Example

```bash
git status
git diff
git add docs/basic-commands.md
git commit -m "Describe the completed change"
git log --oneline
```
## Undoing a staged change

If you accidentally stage a file, you can remove it from the staging area without deleting the file. This allows you to correct the files before committing.

```bash
git restore --staged docs/basic-commands.md
