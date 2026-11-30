<div align="center">

# Gitlet

A miniature Git: a version-control system written from scratch in Java

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JUnit](https://img.shields.io/badge/tests-JUnit%204-25A162)
![Course](https://img.shields.io/badge/UC%20Berkeley-CS%2061B-003262)

<img src="docs/images/demo.gif" alt="Animated terminal demo: init, branch, commit, merge with a conflict, log and find" width="760">

</div>

## Overview

Project 2 for UC Berkeley's CS 61B (Data Structures), built with a partner. Gitlet
re-implements the core of Git's local workflow: staging files, content-addressed commits,
branches, checkout, history, and three-way merges with conflict detection. All repository
state is persisted to a `.gitlet/` directory using Java serialization and SHA-1 hashes.

## Features

| Command | What it does |
|---|---|
| `init` | Create a `.gitlet/` repository with an initial commit on branch `main` |
| `add <file>` / `rm <file>` | Stage a file for addition / removal |
| `commit "<message>"` | Snapshot the staged files into a new commit |
| `log` / `global-log` | Show the current branch's history / every commit ever made |
| `find "<message>"` | Print the ids of commits with the given message |
| `status` | Show branches, staged files and files staged for removal |
| `checkout -- <file>` | Restore a file from the head commit |
| `checkout <commit id> -- <file>` | Restore a file from a given commit |
| `checkout <branch>` | Switch branches, updating the working directory |
| `branch <name>` / `rm-branch <name>` | Create / delete a branch pointer |
| `reset <commit id>` | Move the current branch to a commit and check out its files |
| `merge <branch>` | Three-way merge of a branch into the current one |

## Demo

The animation above is a real recording of this code. The same session as text
(`gitlet` = `java -cp out gitlet.Main`): commit on two branches, merge them, and resolve
the result. `groceries.txt` merges cleanly; `hello.txt` was changed on both branches, so
Gitlet writes conflict markers.

```console
$ gitlet init
$ echo "Hello, Gitlet" > hello.txt
$ echo "- milk" > groceries.txt
$ gitlet add hello.txt
$ gitlet add groceries.txt
$ gitlet commit "Add hello and groceries"
$ gitlet branch feature
$ gitlet checkout feature
$ echo "- eggs" >> groceries.txt
$ echo "Hi from feature" > hello.txt
$ gitlet add groceries.txt
$ gitlet add hello.txt
$ gitlet commit "Feature edits"
$ gitlet checkout main
$ echo "Hello, world" > hello.txt
$ gitlet add hello.txt
$ gitlet status
=== Branches ===
*main
feature

=== Staged Files ===
hello.txt

=== Removed Files ===

=== Modifications Not Staged For Commit ===

=== Untracked Files ===
$ gitlet commit "Update greeting on main"
$ gitlet merge feature
Encountered a merge conflict.
$ cat groceries.txt
- milk
- eggs
$ cat hello.txt
<<<<<<< HEAD
Hello, world
=======
Hi from feature
>>>>>>>
$ gitlet log
===
commit 960443e13eec19db9ce606116cd839181fffeeac
Date: Sun Nov 29 23:52:59 2026 -0800
Merged feature into main.

===
commit 5bfa432ac54129a7328a72d7f4c7e8e76475452e
Date: Sun Nov 29 23:52:59 2026 -0800
Update greeting on main

===
commit 1acf85eeaf99c89d2e2a02a9f20318888fb2070d
Date: Sun Nov 29 23:52:59 2026 -0800
Add hello and groceries

===
commit 3dce0c510a022e72a610b7673e28ca14ea330601
Date: Thu Jan 1 00:00:00 1970 -0800
initial commit
$ gitlet find "Feature edits"
00572d6ee4b25aaab34bbf92af7a4ce0018de8f1
```

<p align="center">
  <img src="docs/images/merge-conflict.svg" alt="Merge conflict markers written by gitlet merge" width="560">
</p>

All **40/40** course integration tests pass (see [Getting Started](#getting-started)).

## How It Works

- **Content-addressed storage.** A `Blob` stores a file's bytes and is identified by the
  SHA-1 of its name and contents. A `Commit` stores its message, timestamp, parent id(s)
  and a map from file names to blob ids; its id is the SHA-1 of the serialized commit.
- **On-disk layout.** `.gitlet/` contains `commit/` and `blobs/` (serialized objects named
  by id), `staging/` and `remove/` (the staging area), `branch/` (one file per branch
  holding its head commit id) and `head/` (the current commit and current branch name).
- **Branches are pointers.** Creating a branch just writes the current commit id to a new
  file; checking out a branch rewrites tracked files and refuses to overwrite untracked ones.
- **Merge.** Gitlet finds the split point (the latest common ancestor, following both
  parents of a merge commit), then compares each file across split / current / given
  versions: files changed only in the given branch are checked out and staged, files
  changed only in the current branch are kept, and files changed differently in both are
  written with `<<<<<<< HEAD` / `=======` / `>>>>>>>` markers. Fast-forward and
  "given branch is an ancestor" cases are detected first. The result is a merge commit
  with two parents.

## Project Structure

```
.
├── src/gitlet/
│   ├── Main.java            # command-line entry point and argument dispatch
│   ├── Repository.java      # all commands: init/add/commit/log/checkout/merge/...
│   ├── Commit.java          # commit object (message, timestamp, parents, file map)
│   ├── Blob.java            # file contents, identified by SHA-1
│   ├── Utils.java           # hashing, serialization and file helpers (course-provided)
│   ├── GitletException.java # (course-provided)
│   ├── Dumpable.java        # debugging helpers (course-provided)
│   └── DumpObj.java
├── tests/
│   ├── GitletTests.java     # course-provided JUnit integration tests
│   └── test_files/          # input files used by the tests
├── docs/images/             # README images
└── archive/                 # original course config files
```

## Getting Started

Prerequisites: JDK 17+. JUnit 4 (`junit-4.13.2.jar`, `hamcrest-core-1.3.jar`) for the tests.

```bash
# Build
javac -d out src/gitlet/*.java

# Use it in any directory
mkdir demo && cd demo
java -cp ../out gitlet.Main init
echo "hello" > a.txt
java -cp ../out gitlet.Main add a.txt
java -cp ../out gitlet.Main commit "Add a.txt"
java -cp ../out gitlet.Main log
```

Run the tests (they must run inside a directory named `testing`, next to `test_files/`):

```bash
javac -cp junit-4.13.2.jar -d out src/gitlet/*.java tests/GitletTests.java
mkdir -p tests/testing && cd tests/testing
java -Djava.security.manager=allow \
  -cp ../../out:../../junit-4.13.2.jar:../../hamcrest-core-1.3.jar \
  org.junit.runner.JUnitCore GitletTests
```

## Tech Stack

Java 17, Java serialization, SHA-1 (`java.security.MessageDigest`), JUnit 4.

## Acknowledgments

Built for UC Berkeley CS 61B (Data Structures) with Ziyang Zeng. `Utils`, `Dumpable`,
`DumpObj`, `GitletException`, the `Main` skeleton and `GitletTests` were provided by course
staff; we implemented `Repository`, `Commit`, `Blob` and the command handling.
