# Security Learning Journey 🔐

Final-year Computer Science student working toward Network Security Engineering.

Started this log on **1 December 2026**.

This repository documents my practical cybersecurity learning journey, including CTF challenges, tools, techniques, lessons learned and areas for improvement.

My focus is on understanding the techniques behind each challenge rather than simply collecting flags.

---

## CTF Practice — CyLab Security Academy

| Date | Challenge | Category | What I learned |
|---|---|---|---|
| 2026-12-01 | Obedient Cat | General Skills | Flags can be stored "in the clear", meaning in plain sight. Always inspect provided files before assuming a complicated solution is needed. |
| 2026-12-01 | Trust But Verify | AI | Using Netcat (`nc`) to connect to a remote service, understanding terminal prompts, interrupting processes with Ctrl+C and recalling commands using the up arrow. |
| 2026-12-02 | Trust But Verify | Forensics | Using SSH, Linux commands, SHA-256 checksums and file integrity verification to identify and decrypt a target file. |
| 2026-12-02 | OSINT Password Recovery | OSINT / Password Security | Using personal information to generate targeted password wordlists with CUPP, then recovering a password through SHA-1 hash comparison. |

---

# 1. Obedient Cat

**Date:** 1 December 2026  
**Category:** General Skills

### Key learning points

- Flags can sometimes be stored in plain sight.
- Not every CTF challenge requires advanced exploitation.
- Inspect the files and information provided before attempting complicated techniques.

**Main takeaway:** Start with the basics. Sometimes the answer is right in front of you.

---

# 2. Trust But Verify — AI

**Date:** 1 December 2026  
**Category:** AI

### Tools

- Netcat (`nc`)
- Linux terminal

### Commands and concepts

Connect to a remote service:

```bash
nc hostname port
```

Terminal shortcuts:

| Shortcut | Function |
|---|---|
| Ctrl + C | Interrupts a running process or connection |
| Up arrow | Recalls the previous command |
| `$` | Represents the shell prompt; it is not part of the command |

### What I learned

- Netcat can establish connections to remote network services.
- Understanding how to interact with a remote service through a terminal.
- Recognising terminal prompts and command syntax.
- Using keyboard shortcuts to navigate the terminal.

**Main takeaway:** Netcat is a useful networking tool for interacting with services over TCP or UDP.

---

# 3. Trust But Verify — Forensics

**Date:** 2 December 2026  
**Category:** Forensics

### Objective

Identify a file whose SHA-256 checksum matches a provided checksum, then decrypt the matching file using a supplied script.

### Tools used

- SSH
- Linux terminal
- SHA-256
- Shell scripts

### Commands used

**1. Connect to a remote machine**

```bash
ssh -p PORT username@hostname
```

SSH (Secure Shell) provides encrypted remote access to another machine.

**2. List files**

```bash
ls
```

Lists files and directories in the current working directory.

**3. Inspect files in a directory**

```bash
ls files
```

**4. Calculate SHA-256 hashes**

```bash
sha256sum files/*
```

Calculates the SHA-256 hash of every file in the `files` directory.

**5. Identify the matching file**

Compared the calculated hashes against the expected checksum.

The matching file was:

```text
files/a1859a21
```

**6. Execute the decryption script**

```bash
./decrypt.sh files/a1859a21
```

### Result

Recovered flag:

```text
academy{trust_but_verify_a1859a21}
```

### Security concepts learned

- **SSH:** Secure remote access to machines.
- **SHA-256:** A cryptographic hash function that produces a 256-bit digest.
- **File integrity verification:** Comparing a calculated hash against a trusted checksum.
- **Shell scripts:** Executing scripts from the Linux command line.
- **Linux navigation:** Working with files and directories.

### Practical lessons

- Linux commands are case-sensitive.
- `ls` uses a lowercase L, not an uppercase I.
- The `$` symbol in command examples represents the shell prompt.
- Ctrl+C interrupts a running process. It can also terminate an active challenge interaction.
- The up arrow recalls previously executed commands.

**Main takeaway:** A cryptographic hash can help verify whether a file matches an expected version. Trust, but verify.

---

# 4. OSINT Password Recovery

**Date:** 2 December 2026  
**Category:** OSINT / Password Security

### Objective

Recover a password from its SHA-1 hash using personal information to generate a targeted password wordlist.

### Information provided

The challenge supplied three files:

| File | Purpose |
|---|---|
| `userinfo.txt` | Personal information about the target |
| `hash.txt` | SHA-1 hash of the password |
| `check_password.py` | Python script for checking password guesses |

### Target information

| Field | Information |
|---|---|
| First name | Alice |
| Surname | Johnson |
| Nickname | AJ |
| Birthdate | 15-07-1990 |
| Partner | Bob |
| Child | Charlie |

### Tools used

- CUPP (Common User Passwords Profiler)
- Python 3
- hashlib
- SHA-1
- Linux terminal

### Step 1: Understand the SHA-1 hash

The challenge provided this hash:

```text
3d92bc3071ba0fb04cf57eaabc3d23135dbce2d0
```

SHA-1 produces a 160-bit hash, normally represented as 40 hexadecimal characters.

A hash is not simply decrypted to reveal its original input. Instead, candidate passwords can be hashed and compared against the target hash.

### Step 2: Check CUPP

```bash
cupp -h
```

Confirmed that CUPP was installed and available.

CUPP is a password profiling tool that generates targeted wordlists using information about a person.

### Step 3: Generate a wordlist

```bash
cupp -i
```

Used interactive mode to enter the target's personal details.

CUPP generated:

```text
alice.txt
```

The generated wordlist contained **5,251 password combinations**.

### Step 4: Prepare the wordlist

The supplied Python script expected a file named `passwords.txt`, so I copied the generated wordlist:

```bash
cp alice.txt passwords.txt
```

### Step 5: Understand the password-checking script

The provided Python script used:

```python
import hashlib
```

To calculate the SHA-1 hash of each candidate:

```python
hashlib.sha1(password.encode()).hexdigest()
```

It then compared the calculated hash against the target hash.

If both hashes matched, the original password was recovered.

### Step 6: Recover the password

After recreating the required hash file in the webshell, I used a Python one-line command to check the wordlist directly.

```bash
python3 -c 'import hashlib; h=open("hash.txt").read().strip(); print(next((p.strip() for p in open("passwords.txt") if hashlib.sha1(p.strip().encode()).hexdigest()==h), "No match found"))'
```

### Result

Recovered password:

```text
aliceaj7515
```

Recovered flag:

```text
academy{aliceaj7515}
```

### Security concepts learned

- **OSINT:** Gathering and analysing publicly available information.
- **Password profiling:** Using personal information to generate likely password combinations.
- **CUPP:** Generating customised password wordlists.
- **SHA-1:** A cryptographic hash function.
- **Dictionary attacks:** Testing candidate passwords against a known hash.
- **Python hashlib:** Using Python to calculate and compare cryptographic hashes.

### Practical lessons

- A password wordlist is a file, not a command.
- The filename expected by a Python script must match the actual filename.
- Windows Downloads and a remote Linux webshell are separate environments.
- Linux supports creating files directly from the terminal.
- `nano` is a terminal text editor, but alternative methods can be used to create files.
- Python can execute short scripts directly from the command line using `python3 -c`.

**Main takeaway:** Personal information can make passwords predictable. Avoid using names, birthdays, nicknames and family details as the foundation of passwords.

---

# Overall Learning Summary

## Tools encountered

| Tool | What it does |
|---|---|
| Netcat | Connects to network services |
| SSH | Provides secure remote shell access |
| Linux terminal | Executes commands and manages files |
| SHA-256 | Calculates cryptographic hashes |
| SHA-1 | Calculates cryptographic hashes |
| CUPP | Generates targeted password wordlists |
| Python | Automates password testing |
| hashlib | Provides cryptographic hashing functions in Python |

## Skills practised

- [x] Connecting to remote services
- [x] Navigating a Linux terminal
- [x] Working with files and directories
- [x] Using Netcat
- [x] Using SSH
- [x] Calculating cryptographic hashes
- [x] Verifying file integrity
- [x] Generating targeted password wordlists
- [x] Understanding dictionary attacks
- [x] Using Python for hash comparison

## Personal reflections

These challenges introduced me to practical cybersecurity techniques beyond theoretical learning.

I struggled with terminal commands, syntax, file locations and understanding how different tools work together. I also made mistakes while navigating the Linux environment.

However, I learned to troubleshoot, read command output and understand the purpose behind the tools I was using.

My biggest lesson so far is that cybersecurity requires patience, curiosity, problem-solving and continuous practice.

I am documenting both my successes and mistakes because the goal is to build practical competence, not just collect certificates or flags.

---

**Learning status:** Beginner — actively building practical skills in network security, Linux, cryptography and offensive security fundamentals.

*All password testing and security exercises documented here were performed within authorised CTF training environments.*


## Security Projects
- [SentinelLite](https://github.com/ConstanceNyaradzo/SentinelLite): lightweight IoT/edge intrusion detection
