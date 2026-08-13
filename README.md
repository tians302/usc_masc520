# MASC 520: Introduction to Git and GitHub

This repository supports the MASC 520 introductory lecture on version control.
It contains small **Hello, world** programs in several languages and a practical
reference for the Git and GitHub workflow used in this course.

The examples also demonstrate an important point: **Git is language-agnostic**.
Git tracks changes to files, whether the project uses Python, JavaScript,
Jupyter Notebook, Fortran, Markdown, or another format.

## Learning goals

After working through this repository, you should be able to:

- explain the difference between **Git** and **GitHub**
- create or clone a repository
- inspect, stage, and commit a change
- read basic Git history and diffs
- create a branch and merge it
- synchronize local work with a GitHub remote
- open a pull request

## Repository contents

```text
usc_masc520/
├── .gitignore
├── README.md
├── test1.md
├── examples/
│   ├── hello.py
│   ├── hello.js
│   ├── hello.ipynb
│   └── hello.f90
└── slides/
    └── README.md
```

GitHub recognizes and displays many file types. In this repository, GitHub will:

- syntax-highlight the Python, JavaScript, and Fortran source files
- render `README.md` as formatted documentation
- render `hello.ipynb` as a notebook with Markdown, code, and saved output

## Run the Hello World examples

The exact command names can vary by operating system and installation.

### Python

```bash
python3 examples/hello.py
```

Expected output:

```text
Hello, world from Python!
```

### JavaScript

Install [Node.js](https://nodejs.org/) and run:

```bash
node examples/hello.js
```

Expected output:

```text
Hello, world from JavaScript!
```

### Jupyter Notebook

If Jupyter is installed locally:

```bash
jupyter lab examples/hello.ipynb
```

You can also open `examples/hello.ipynb` on GitHub to view the rendered notebook
without executing it. GitHub displays saved output, but GitHub's normal file
view does not run notebook cells.

### Fortran

With GNU Fortran installed:

```bash
gfortran examples/hello.f90 -o hello_fortran
./hello_fortran
```

Expected output may contain leading spaces, depending on the compiler:

```text
Hello, world from Fortran!
```

The compiled executable is ignored by `.gitignore`; the source file remains
tracked.

---

## 1. Why version control?

Manually creating files such as `final.py`, `final_v2.py`, and
`final_really_final.py` quickly becomes confusing. It does not reliably answer:

- Which version is current?
- What changed between two versions?
- Who made a change, and why?
- Can one mistake be undone without losing later work?
- Can multiple people work on the project safely?

A **version control system (VCS)** records meaningful checkpoints over time. It
helps us compare versions, recover earlier work, understand decisions, and
combine contributions.

## 2. Git versus GitHub

### Git

**Git** is distributed version-control software. It runs on your computer and
records commits, branches, tags, and merges. Most local Git operations work
without an internet connection.

### GitHub

**GitHub** is an online collaboration platform built around Git repositories.
It hosts remote copies and adds features such as:

- pull requests and code review;
- issues and project discussions;
- collaborator permissions;
- web-based history and file browsing; and
- automated checks and workflows.

> Git is the version-control tool. GitHub is one place where people host and
> collaborate on Git repositories.

## 3. Repository and commit model

A **repository** (or **repo**) is a project tracked by Git. A local repository
has three important areas:

1. **Working tree** — the files currently being edited.
2. **Staging area** — the changes selected for the next commit.
3. **Repository history** — the saved commits inside the hidden `.git`
   directory.

```text
working tree  -- git add -->  staging area  -- git commit -->  history
```

A **commit** is a saved checkpoint. It records a snapshot of tracked content
plus metadata such as the author, time, parent commit, and message.

Committing and pushing are different:

- `git commit` saves a checkpoint in the **local** repository.
- `git push` sends local commits to a **remote** repository.

## 4. Install and configure Git

Download Git from <https://git-scm.com/downloads>, then verify the installation:

```bash
git --version
```

Set the identity written into new commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

This configuration identifies the **author of a commit**. It does not log you
in to GitHub.

To authenticate command-line access to GitHub, use one of GitHub's supported
methods, such as GitHub CLI, HTTPS credentials, or SSH keys. With GitHub CLI:

```bash
gh auth login
gh auth status
```

Use an email connected to your GitHub account if you want GitHub to associate
your commits with your profile. A GitHub-provided private `noreply` email can be
used if you prefer not to publish a personal address.

## 5. Start a repository

There are two common starting points.

### Start a new local project

```bash
mkdir my-project
cd my-project
git init
```

### Clone an existing remote project

```bash
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
```

`git clone` copies the files and Git history and normally creates a remote named
`origin` automatically.

## 6. The everyday local workflow

The most important loop is:

```text
edit -> status/diff -> add -> commit -> repeat
```

Example:

```bash
# See the current state.
git status

# Inspect unstaged changes.
git diff

# Select specific changes for the next commit.
git add examples/hello.py README.md

# Review what is staged.
git diff --staged

# Save the checkpoint locally.
git commit -m "Add Python greeting example"
```

`git status` is the best first command when the repository state is unclear. It
shows the current branch and identifies untracked, modified, and staged files.

Prefer `git add <file>` while learning. `git add .` is convenient, but it can
stage unrelated changes if it is used without first checking `git status` and
`git diff`.

## 7. Inspect history

```bash
# Compact history for the current branch.
git log --oneline

# Show branches and merges as a graph.
git log --oneline --graph --decorate --all

# Inspect one commit.
git show <commit-id>

# Compare two commits.
git diff <older-commit>..<newer-commit>
```

`HEAD` refers to the currently checked-out commit. Usually, `HEAD` points to the
tip of the current branch.

## 8. Write useful commits

A good commit should represent one understandable change. Before committing:

- inspect the staged diff;
- avoid mixing unrelated edits;
- make sure the code still runs or the tests still pass; and
- write a message that explains the result of the change.

Good examples:

```text
Add JavaScript greeting example
Fix endpoint weights in quadrature rule
Document solver inputs and outputs
```

Weak examples:

```text
updates
stuff
final version
```

Small, focused commits are easier to review, explain, combine, and undo.

## 9. Branches

A **branch** is a movable name pointing to a commit. Branches allow a new line
of work to develop without immediately changing `main`.

Create and switch to a branch:

```bash
git switch -c test
```

Older tutorials may show the equivalent command:

```bash
git checkout -b test
```

List branches and make a commit:

```bash
git branch
git status

# Edit a file, then:
git add <file>
git commit -m "Describe the change"
```

Switch back to the main branch and merge:

```bash
git switch main
git merge test
```

Run relevant tests after a merge. Delete a local branch after its work has been
merged and is no longer needed:

```bash
git branch -d test
```

## 10. Remotes: fetch, pull, and push

A **remote** is a named URL for another Git repository. `origin` is the
conventional name for the repository from which you cloned.

```bash
git remote -v
```

The main synchronization commands do different jobs:

```bash
git fetch origin   # download remote history without integrating it
git pull           # fetch and integrate into the current branch
git push           # upload local commits
```

Publish a new branch and remember its upstream tracking branch:

```bash
git push -u origin test
```

After `-u` establishes tracking, later `git push` and `git pull` commands can
usually omit the remote and branch names.

The name `origin/main` is a **remote-tracking branch** in your local repository.
It records where Git last saw the remote's `main` branch. It is updated by
commands such as `git fetch` and `git pull`.

## 11. Clone versus fork

| Question | Clone | Fork |
|---|---|---|
| Where is the copy created? | On your computer | In your GitHub account |
| How is it created? | `git clone <URL>` | Click **Fork** on GitHub |
| What is it? | A standard Git operation | A GitHub platform feature |
| Typical use | Work with a repository you can access | Contribute without direct push access |

If you can contribute directly to the shared course repository, clone it,
create a branch, push the branch, and open a pull request.

If you cannot push to the original repository, fork it on GitHub and clone
**your fork**:

```bash
git clone https://github.com/YOUR-USERNAME/REPOSITORY.git
cd REPOSITORY
```

In this workflow:

- `origin` should normally point to **your fork**; and
- `upstream` should point to the **original repository**.

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/REPOSITORY.git
git remote -v
git fetch upstream
```

Update local `main` from the original repository:

```bash
git switch main
git pull upstream main
git push origin main
```

Then create a branch on your updated `main`:

```bash
git switch -c test
```

## 12. Pull requests

A **pull request (PR)** is a GitHub discussion around a proposed set of changes.
It is not a Git command.

A common workflow is:

1. update `main`;
2. create a focused branch;
3. edit and test;
4. inspect, stage, and commit;
5. push the branch;
6. open a pull request;
7. review the diff and automated checks;
8. discuss or revise the work; and
9. merge the approved pull request.

Example command sequence:

```bash
git switch main
git pull
git switch -c test

# Edit files.
git status
git diff
git add <files>
git diff --staged
git commit -m "Add a focused change"
git push -u origin test
```

On GitHub, open a pull request from `test` into `main`. A useful PR description
states:

- what changed;
- why it changed;
- how the result was tested; and
- anything the reviewer should examine closely.

## 13. Merge conflicts

A conflict occurs when Git cannot safely decide how to combine changes. This
often happens when two branches change the same lines differently.

Conflict markers look like:

```text
<<<<<<< HEAD
content from the current branch
=======
content from the branch being merged
>>>>>>> test
```

To resolve a conflict:

1. open each conflicted file;
2. decide the intended final content;
3. remove all conflict markers;
4. run the code or tests;
5. stage the resolved files with `git add`; and
6. complete the merge with `git commit` if Git requests it.

To abandon an in-progress merge and return to the pre-merge state:

```bash
git merge --abort
```

Conflicts are not evidence that someone did something wrong. They are requests
for a human decision.

## 14. `.gitignore`: track the project, not local clutter

The `.gitignore` file tells Git which **untracked** files should normally remain
untracked. This repository ignores:

- PowerPoint lecture files in `slides/`;
- the course lecture deck pattern `MASC520-GitIntro-*.pptx`;
- Python caches and virtual environments;
- Jupyter checkpoint directories;
- `node_modules`;
- compiled Fortran artifacts; and
- generated results, logs, local environment files, and common editor clutter.

Check whether a path is ignored and why:

```bash
git check-ignore -v slides/MASC520-GitIntro-26F-TS.pptx
```

Important: `.gitignore` does not remove a file that is already tracked. To stop
tracking a file while keeping the local copy:

```bash
git rm --cached path/to/file
git commit -m "Stop tracking generated file"
```

Do not commit passwords, private keys, access tokens, or other secrets. If a
secret is committed, removing it in a later commit does not make it safe. Revoke
or rotate it immediately and contact the instructor if help is needed.

## 15. README files and reproducibility

A useful project README should answer:

- What problem does the project solve?
- What assumptions and numerical methods does it use?
- What software and versions are required?
- How are dependencies installed?
- How are the code and tests run?
- What inputs and outputs should users expect?
- How are figures and results reproduced?
- Who maintains the project, and how should contributions be proposed?

For computational mathematics, document parameters, units, tolerances, random
seeds, data sources, and numerical assumptions when they affect reproducibility.

## 16. Undo changes safely

First inspect the repository:

```bash
git status
git diff
```

Discard an unstaged change to one file:

```bash
git restore path/to/file
```

Unstage a change but keep the edited file:

```bash
git restore --staged path/to/file
```

Undo a committed change by creating a new commit:

```bash
git revert <commit-id>
```

`git revert` is usually the safer choice for history that has already been
shared. Avoid force-pushing or rewriting shared history unless the team has
explicitly agreed to it. Before using an unfamiliar destructive command, save
important work, read `git status`, and ask for help.

## 17. Common beginner problems

### “Nothing added to commit”

Run `git status`. Stage the intended files with `git add <file>`, then commit.

### “Rejected: non-fast-forward”

The remote contains work your local branch does not yet contain. Fetch or pull,
understand and integrate the new commits, resolve conflicts if necessary, and
then push again. Do not respond automatically with a force push.

### “A branch named `main` already exists”

That is not a problem; it means the branch already exists. Switch to it:

```bash
git switch main
```

### Detached `HEAD`

You checked out a commit rather than a named branch. If you only wanted to
inspect it, switch back to a branch:

```bash
git switch main
```

If you created valuable commits while detached, ask for help or create a branch
pointing to the current commit before switching away.

### A file is not appearing in `git status`

It may be ignored:

```bash
git check-ignore -v path/to/file
```

### Authentication failed

Commit identity and GitHub login are separate. Check both:

```bash
git config --global --list
gh auth status
```

## 18. Essential command reference

| Goal | Command |
|---|---|
| Create a repository | `git init` |
| Copy a remote repository | `git clone <url>` |
| Check the current state | `git status` |
| Inspect unstaged changes | `git diff` |
| Inspect staged changes | `git diff --staged` |
| Stage selected changes | `git add <file>` |
| Save a local checkpoint | `git commit -m "message"` |
| View compact history | `git log --oneline` |
| View the branch graph | `git log --oneline --graph --decorate --all` |
| Create and switch branch | `git switch -c <branch>` |
| Switch branches | `git switch <branch>` |
| Merge a branch | `git merge <branch>` |
| List remotes | `git remote -v` |
| Download remote history | `git fetch <remote>` |
| Fetch and integrate | `git pull` |
| Publish commits | `git push` |
| Undo a shared commit safely | `git revert <commit>` |

## 19. Suggested practice

Complete one small, understandable pull request:

1. clone the practice repository;
2. create a branch such as `practice/<your-name>`;
3. add one test or improve one documentation line;
4. inspect the change with `git status` and `git diff`;
5. stage and commit the change;
6. push the branch; and
7. open a pull request.

Before submitting, verify:

```bash
git status
git log --oneline -3
```

Success is not a large amount of code. Success is a small change with a clear
history that another person can understand and review.

## Further reading

- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git command reference](https://git-scm.com/docs)
- [GitHub: What is GitHub?](https://docs.github.com/en/get-started/start-your-journey/what-is-github)
- [GitHub: Git basics](https://docs.github.com/en/get-started/git-basics)
- [GitHub: Pull requests](https://docs.github.com/en/pull-requests)
- [GitHub: Ignoring files](https://docs.github.com/en/get-started/git-basics/ignoring-files)

---

## Quick mental model

```text
edit -> status/diff -> add -> commit -> push -> pull request
```

- **Git** records history locally.
- **GitHub** hosts repositories and collaboration.
- **Staging** selects the next commit.
- **Branches** isolate lines of work.
- **Pull requests** review proposed changes.
- **Small commits and clear documentation** make collaboration easier.
