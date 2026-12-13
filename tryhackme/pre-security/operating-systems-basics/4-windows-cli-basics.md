# Windows CLI Basics

Windows is one of the most widely used operating systems in workplaces, and many real-world attacks and investigations involve Windows machines, especially user desktops and laptops. This room is the Windows version of Linux CLI Basics: same skills, different commands.

## What the Windows Command Line Is

The **Command Prompt** (CMD) is a text-based interface for interacting with Windows. Instead of clicking folders and menus, you type commands to list files, move between folders, or check system information. It looks simple but is powerful and widely used.

Why use it (same reasons as Linux):
- Faster than clicking around
- More control
- Many security tools only run in the terminal

Room scenario: Day 2 of the internship, with another note from the supervisor.

## Navigation Commands

| Command | What it does |
|---|---|
| `cd` (no arguments) | Shows the full path of the current directory |
| `dir` | Lists files and folders in the current directory |
| `dir /a` | Lists everything, including hidden items |
| `cd <folder>` | Moves into a folder (example: `cd Documents`) |
| `cd ..` | Moves up one folder |
| `dir /s <filename>` | Searches all subfolders from the current directory and shows the full path if the file exists |
| `cd "<folder_path>"` | Moves to a folder by its full path (quotes help when the path has spaces) |
| `type <filename>` | Prints a file's contents in the terminal |

Notes:
- `cd` does two jobs: with no argument it shows where you are, with a folder name it changes directory.
- Hidden doesn't mean secret. Windows just hides those items by default, and `dir /a` shows them.
- The `/s` flag is what makes `dir` search subfolders.

### Finding a file when you only know its name

1. Open the terminal and check where you are with `cd`
2. List what's around with `dir`, and check for hidden items with `dir /a`
3. Search with `dir /s task_brief.txt` and note the full path in the results
4. Move into the folder that contains the file with `cd "<folder_path>"`
5. Run `dir` to confirm the file is listed
6. Read it with `type task_brief.txt`

## System Information Commands

Before fixing a problem or investigating an incident, analysts want to know who they are, what machine this is, what version of Windows it runs, and how it's connected to the network.

| Question | Command | What to look for |
|---|---|---|
| Who am I logged in as? | `whoami` | The username (different users have different permissions) |
| What is this computer called? | `hostname` | The machine name, which helps identify systems on a network |
| What Windows version is this? | `systeminfo` | OS Name, OS Version, System Type (32-bit or 64-bit) |
| How is it connected to the network? | `ipconfig` | IPv4 Address and Default Gateway |

`systeminfo` prints a lot. You don't need to understand all of it yet, just those three fields.

## Linux vs Windows Commands

| Task | Linux | Windows |
|---|---|---|
| Show current directory | `pwd` | `cd` |
| List files | `ls` | `dir` |
| List including hidden | `ls -al` | `dir /a` |
| Change directory | `cd` | `cd` |
| Go up one level | `cd ..` | `cd ..` |
| Find a file by name | `find ~ -name file` | `dir /s file` |
| Read a file | `cat` | `type` |
| Current user | `whoami` | `whoami` |
| System/OS info | `uname -a`, `cat /etc/os-release` | `systeminfo` |

## Why This Matters

- Not everything is visible in the graphical interface
- Files may be hidden or buried deep in the system
- Analysts often need quick answers without clicking through menus
- Command-line tools are faster, more precise, and easier to automate

Being comfortable here gives you more control and better visibility into a system.

## Skills Built in This Room

- Navigate files and folders without clicking
- Locate files even when you don't know where they are
- Reveal hidden files and directories
- Read file contents from the terminal
- Gather basic system and network information

## Connects to Earlier Notes

- The Windows Basics notes covered the GUI side (File Explorer, Task Manager). This is the same system through the CLI.
- The Linux CLI Basics notes cover the same skills with Linux commands, and the comparison table above lines them up.
- `whoami` ties back to account types and permissions: the user you're logged in as decides what you're allowed to do.

## Hands-On (my own findings, to fill in)

Add my own results from the lab here after running the commands myself: the commands I ran, what they printed, and anything I noticed that was different from Linux.
