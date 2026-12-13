# Operating System Security

Every day you use an operating system, whether on a phone, laptop, or server. The OS sits between the hardware and the applications you run, and it controls how programs access the hardware according to specific rules. Because it holds so much private data, it has to be secured.

## Background: Hardware and the OS

- **Hardware:** the physical parts you can touch (screen, keyboard, printer, USB drive, motherboard). The motherboard holds the CPU and RAM and connects to storage (HDD or SSD).
- **Operating system:** the layer between hardware and applications. Programs can't run directly on the hardware, they run on top of the OS.
- **Examples:** Windows, macOS, iOS, Android, Chrome OS, Linux. Some are built for laptops and desktops (Windows 11, macOS), some for phones (Android, iOS), some for servers (Windows Server, IBM AIX, Oracle Solaris). Linux runs on both personal computers and servers.

## What's at Stake

Phones and computers hold private conversations, photos, email, saved browser passwords, banking apps, work and school files, and copies of IDs. That's why the OS needs protecting.

## The Three Security Pillars (CIA)

- **Confidentiality:** private information is available only to the intended people
- **Integrity:** no one can tamper with files on the system or in transit
- **Availability:** the device works whenever you need it

## Three Weaknesses Attackers Target

1. Authentication and weak passwords
2. Weak file permissions
3. Malicious programs

### 1. Authentication and Weak Passwords

**Authentication** is verifying your identity to a local or remote system. Three main ways:
- **Something you know:** password or PIN
- **Something you are:** fingerprint
- **Something you have:** a phone that receives an SMS code

Passwords are the most common form of authentication, so they're the most attacked. Common mistakes:
- Easy-to-guess passwords
- Reusing the same password across sites
- Using personal details like birthdays or pet names (attackers know people do this)

The UK's NCSC publishes a list of the 100,000 most common passwords. The top of that list includes:
- Number sequences (`123456`, `123456789`, `1234`)
- Dictionary words (`password`, `iloveyou`, `monkey`, `dragon`)
- Keyboard patterns (`qwerty`, `qwertyuiop`, `1q2w3e4r5t`), which look complex but are very predictable

If an attacker guesses the password to your email or social media, they get your private data. A good password is long, unique, and often a passphrase of several unrelated words, stored in a password manager. Swapping letters for numbers (like `o` to `0`) doesn't help much, because attackers try those swaps first.

### 2. Weak File Permissions

**Principle of least privilege:** a file should be accessible only to the people who need it to do their work. In simple terms, "who can access what?"

Weak permissions hurt two pillars:
- **Confidentiality:** attackers can read files they shouldn't
- **Integrity:** attackers can modify files they shouldn't

### 3. Malicious Programs

Depending on the type, malicious programs can attack confidentiality, integrity, and availability.
- **Trojan horses** give the attacker access to your system, so they can read or modify your files
- **Ransomware** attacks availability: it encrypts your files so they're unreadable, and the attacker offers the password only if you pay a ransom

## Hands-On Concepts: Guessing Passwords on a Linux Machine

The lab simulates a typical attack: gain access to a remote system by obtaining a username and guessing the password, then try to escalate privileges.

Key idea: the all-powerful account is **root** on Linux, Android, and Apple systems, and **Administrator** on Windows. Both have complete, unrestricted access to the system.

Scenario: you're hired to check a client's security. At their office you notice a sticky note with a username and a password on a screen, which shows how people leave credentials in plain sight. You test whether it works on the lab machine. Real names for accounts usually come from a login screen, an email signature, a staff directory, or the client. Only test systems you're authorized to test, like this lab.

### Commands from the lab

| Command | What it does |
|---|---|
| `ssh USERNAME@MACHINE_IP` | Log in to a remote machine over SSH |
| `whoami` | Shows which user you're logged in as |
| `ls` | Lists files in the current directory (hidden files not shown) |
| `cat FILENAME` | Prints the contents of a text file |
| `history` | Prints the commands the user has run |
| `su - USERNAME` | Switch to another user from inside a session |
| `ls /home` | Shows one folder per user account on the machine |

### SSH notes

- The first time you connect, SSH warns about the server's authenticity and key fingerprint. Answer `yes` to continue.
- When you type a password over SSH, nothing shows on screen (no stars or dots). It's still being received.
- If a password is rejected: check the IP uses dots, type slowly and press Enter once, remember passwords are case sensitive, and make sure the terminal window has focus.

### Two ways to guess a password manually

1. Not logged in as anyone: `ssh user@MACHINE_IP` and try one password after another
2. Already logged in as another user: `su - user` and try passwords there

## Why This Matters

The room's own example sums it up: reusing passwords means one hacked service exposes your password everywhere else. Weak passwords, careless permissions, and malicious programs each attack one or more of confidentiality, integrity, and availability.

## Connects to Earlier Notes

- Authentication and permissions are the OS security duties from the Operating Systems intro room.
- `whoami`, `ls`, `cat`, and `su` build on the Linux CLI Basics commands.
- Account types in Windows Basics (Guest, Standard, Administrator) are the practical version of least privilege.
- The shared responsibility model from the Cloud notes says identity and access are always yours, which is the same lesson here.

## Hands-On (my own findings, to fill in)

Add my own results from the lab here: how I found the passwords, what I saw after logging in, and anything about the files and `history` output that stood out. Leave out the flags and the passwords themselves.
