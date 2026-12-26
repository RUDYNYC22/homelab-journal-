# homelab-journal-
Linux & Ethical Hacking Learning Log

About this repository

I'm building hands-on Linux administration skills as a foundation for defensive security and ethical penetration testing. All exercises are performed in my own Ubuntu VirtualBox VM or explicitly authorized labs. This repository documents what I have practiced and what I plan to learn next. It is a learning journal, not a claim of professional expertise.
Learning progress
1. Linux navigation and files

Practiced:
- pwd, ls, ls -l, cd for navigation and file inspection.
Absolute and relative paths; home directory `~` and parent directory `..`.
`mkdir`, `mkdir -p`, `touch`, `nano`, `cat`, `cp`, `mv`, `rm`, `rmdir` for basic file work.
Reading file details with `ls -l`.
2. Users, groups, ownership, and permissions

Practiced:
User identity and groups: `whoami`, `id`, `groups`.
Administrative/user context: `sudo`, `su`, `exit`, `adduser`.
File ownership concepts: `chown`, `chgrp`.
Numeric permissions: `600`, `640`, `644`, `660`, `700`, `744`, `750`.
Symbolic permissions: `chmod g+w hello.txt`, `chmod g-w hello.txt`, `chmod u+x,o+r hello.txt`, `chmod u-x,o-r hello.txt`, `chmod ug+x hello.txt`.
Interpreting `-rw-r-----` as owner read/write, group read, others none.
Hands-on milestone: Identified `hello.txt` permissions (`-rw-r-----`), owner (`ubuntu`), and group (`medulla`) in a practice environment. Completed a three-question foundations quiz correctly.
3. Linux processes and process ownership
Practiced:
`echo $$` to inspect the current Bash shell PID.
`ps`, `ps -p PID`, `ps -e`, `ps -ef`, `ps -u root`, `ps -u medulla`.
Reading PID, PPID, UID, TTY, TIME, and CMD columns.
Distinguishing a process owner (user account) from a directory location.
`ps -o pid,ppid,cmd -p $$` and `pstree -lsp $$` to trace process ancestry.
Identified `ptyxis-agent` as the parent of the Bash shell in my Ubuntu VM.
Learned that `ps` shows a snapshot and a process may exit before a later lookup.
4. Process states and job control
Practiced:
`R`: running/runnable; `S`: interruptible sleep; `T`: stopped/suspended.
Interpreting `Ss` as sleeping and session leader.
`sleep 60`, Ctrl+Z, `jobs`, `fg %1`, and `bg %1`.
Difference between a stopped job and a completed process.
`jobs` lists jobs managed by the current shell, not every process on Ubuntu.
5. Process signals
Practiced:
`sleep 300 &`, `sleep 600 &`, `jobs -l`, `kill -TERM PID`, `ps -p PID`.
SIGTERM requests termination; it does not guarantee immediate exit.
A completed process may produce `No such process` when targeted by an old PID.
Successfully targeted a test `sleep 600` process (PID 4343); subsequent `jobs` output was empty. Further PID-level verification is a useful follow-up.
VM setup milestone
Reinstalled Ubuntu in VirtualBox after discovering that an earlier session used a temporary `/cow overlay` live environment.
Verified the installed root filesystem reported `/dev/sda3 ext4`.
Learned the difference between an Ubuntu ISO (installation media) and a VDI (virtual disk).
Skills demonstrated independently
Numeric and symbolic `chmod` practice.
Reading permissions and identifying owners/groups.
Explaining `ps -e`, `ps -u`, PID/PPID relationships, and `R`/`S`/`T` states.
Identifying and inspecting shell/parent processes.
Starting, suspending, resuming, and requesting termination of harmless test jobs.
Topics to review
Directory paths versus user accounts versus processes.
CPU time versus elapsed time.
How PID and PPID map to parent/child processes, including when a parent is absent from a partial list.
The difference between suspended, sleeping, and terminated processes.
Verify termination using both `jobs` and `ps -p PID`.
Roadmap
[x] Linux navigation and file basics (introductory practice)
[x] Users, groups, and permissions (introductory practice)
[x] Process inspection and process states (introductory practice)
[x] Job control and SIGTERM (introductory practice)
[ ] Process signals: SIGINT, SIGSTOP, SIGCONT; safe process cleanup
[ ] Services with `systemctl`
[ ] Packages and logs (`apt`, `journalctl`)
[ ] Bash scripting fundamentals
[ ] Networking: IP addresses, DNS, ports, HTTP
[ ] Defensive security and explicitly authorized practice labs
Safety and scope
All commands and experiments are limited to my own Ubuntu VM or intentionally authorized training environments. I will not scan, access, or test systems without permission.
Next practical milestone
Start a harmless background process, inspect its PID and state, send SIGTERM, and verify that it is no longer running. Record the commands and observed output, without publishing credentials or private data.
