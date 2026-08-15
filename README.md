# Linux Command Line and Cybersecurity Practical Portfolio

> A complete intermediate Linux and cybersecurity practical portfolio. Twenty cmdchallenge.com levels are documented with the exact command, a plain English explanation and screenshot proof for each one, alongside two TryHackMe rooms finished at one hundred percent, a glossary of the core commands used, and a written reflection on the whole exercise.

## Table of Contents

- [Overview](#overview)
- [Contents](#contents)
- [Part A: CMD Challenge](#part-a-cmd-challenge)
- [Part B: TryHackMe Labs](#part-b-tryhackme-labs)
- [Key Concepts](#key-concepts)
- [Evidence](#evidence)
- [Author](#author)
- [Notice](#notice)

## Overview

This repository contains the practical work and final report for an intermediate Linux and
cybersecurity assignment. The aim was to build genuine command line fluency rather than
memorise syntax, so every level recorded here was solved in a live terminal and captured at
the moment it passed.

The work splits into two halves. Part A is twenty levels of cmdchallenge.com, a browser based
terminal that will not advance until your command is actually correct. Part B is a set of
TryHackMe rooms that supply the reasoning behind the typing, covering what security work looks
like as a career and what a computer is doing between the power button and the desktop.

The full write up, including the reflection and all screenshots, is in
`Abdullah_Zubair_AQT-1203_Intermediate_Assignment.pdf`.

## Contents

```
.
├── README.md
├── Intermediate_Assignment_Completed.pdf     Final report, 18 pages
└── /screenshots                              Evidences
```

## Part A: CMD Challenge

Twenty levels completed at [cmdchallenge.com](https://cmdchallenge.com). Every level below has
a matching screenshot in this repository.

| Level | Command | What it does |
|:---:|---|---|
| 1 | `echo "hello world"` | Prints a line of text to the screen |
| 2 | `pwd` | Shows the full path of the current folder |
| 3 | `ls` | Lists the names of files in the current folder |
| 4 | `cat access.log` | Prints a whole file from top to bottom |
| 5 | `tail -n 5 "access.log"` | Prints only the last five lines |
| 6 | `touch take-the-command-challenge` | Creates an empty file |
| 7 | `mkdir -p tmp/files` | Creates a folder and any missing parent folders |
| 8 | `cp take-the-command-challenge tmp/files` | Copies a file into another folder |
| 9 | `mv take-the-command-challenge tmp/files` | Moves a file into another folder |
| 10 | `ln -sn tmp/files/take-the-command-challenge take-the-command-challenge` | Creates a symbolic link to the real file |
| 11 | `rm -rf .* *` | Deletes everything including hidden dot files |
| 12 | `rm -rf **/*.doc` | Deletes every file with a given extension |
| 13 | `grep "GET" access.log` | Prints only the lines containing a pattern |
| 14 | `grep -l "500" *` | Prints the names of files that contain a match |
| 15 | `find . -name "access.log*"` | Prints relative paths of files matching a name |
| 16 | `grep -rh "500" --include="access.log*"` | Searches subfolders and hides the file names |
| 17 | `cat **/access.log* \| awk '{print $1}'` | Extracts the first column from each line |
| 18 | `ls -1 \| wc -l` | Counts the files in the current folder |
| 19 | `cat access.log \| sort` | Prints a file with its lines in order |
| 20 | `grep "GET" access.log \| wc -l` | Counts the lines that contain a pattern |

## Part B: TryHackMe Labs

| Room | Focus | Length | Status |
|---|---|:---:|---|
| [Starting Out in Cyber Sec](https://tryhackme.com/room/startingoutincybersec) | Offensive and defensive security, career paths | 10 min | Completed, 100 percent |
| [Inside a Computer System](https://tryhackme.com/room/insideacomputer) | Hardware components and the boot sequence | 45 min | Completed, 100 percent |

Each room is written up in the report against six headings: completion status, main concepts,
important commands and techniques, practical tasks completed, evidence, and key learning
points. No walkthroughs, task answers or spoilers are published here.

## Key Concepts

Eight ideas that carried most of the weight across the assignment:

| Concept | Why it matters |
|---|---|
| `echo` | Sends text onward, useful for checking a value before trusting it |
| `cat` | Prints an entire file, fine when small and unwieldy on a large log |
| `tail` | Reads only the newest lines, since logs grow downward |
| `mkdir -p` | Builds a whole chain of folders in one step |
| Symbolic links | A signpost to the real file rather than a second copy |
| `grep` | The workhorse for finding patterns inside text |
| Pipes | Pass output from one command straight into the next |
| `awk` | Splits a line into columns and pulls out the field you need |

## Evidence

All screenshots were taken during the work itself. Each CMD Challenge image shows the
challenge text and the command entered, and the badge row along the top grows by one animal
for every level solved, giving a visible record of progress across the set. The two room
images show the completion bar at one hundred percent with every task ticked.

## Author

Created and maintained by **Abdullah Zubair**  
- GitHub: [@AvatarParzival](https://github.com/AvatarParzival)
- LinkedIn: [Abdullah Zubair](https://www.linkedin.com/in/abdullahzubairr)
- Email: [abdullah69zubair@gmail.com](abdullah69zubair@gmail.com)
## Notice

This repository is a personal coursework record kept for reference and portfolio purposes.
All practical work was completed independently. If you are taking the same course, please use
it to understand the reasoning rather than to copy the answers.
