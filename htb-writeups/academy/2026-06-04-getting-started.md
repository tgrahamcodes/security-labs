# Getting Started

## HTB Academy's Tutorial Box, and the File It Didn't Mean to Teach Me

**Author:** Tom Graham
**Platform:** Hack The Box Academy — Getting Started module
**Stack:** nmap, FTP, Telnet, NetExec, smbclient
**Series:** Security Research Portfolio — tgraham.dev

**Disclaimer:** This is an authorized, intentionally vulnerable target on the Hack The Box platform. Nothing here is pointed at anything I do not own or have permission to test. The only thing under attack in this lab is a box that exists to be attacked.

---

## Overview

This is the box at the end of HTB Academy's *Getting Started* module, and nothing in it is hard — that is the point. It practically leaves sticky notes with the answers on them. It is a guided tour through the loop you will run on every box afterward: enumerate, find a credential someone left lying around, reuse it somewhere it should not work, collect the flag.

I am writing it up anyway, partly because the muscle memory it builds is the muscle memory everything else depends on, and partly because the box hides a much better lesson one directory past the objective. The flag is the assignment. What is sitting next to the flag is the actual education.

**Target:** `10.129.42.254`
**Attacker:** `10.10.14.206`

---

## Reconnaissance

Service scan first, with a look at the Tomcat instance the module points you toward on 8080:

```bash
nmap -sV -p8080 10.129.42.254
```

Then a full-range scan, because the obvious ports are rarely the whole story:

```bash
sudo nmap -p- --open --min-rate 5000 -Pn -n 10.129.42.254
```

This turned up two things the first scan missed: a Telnet listener on a custom port and an open FTP service. Both are cleartext protocols nobody should be running in 2026, which is exactly why they are here.

---

## Credential Discovery: FTP

The FTP service let me in, and a directory listing turned up a `login.txt` sitting in the open. Inside were administrative credentials in cleartext:

```bash
$ cat login.txt
admin:ftp@dmin123
```

`ftp@dmin123` is a password whose entire security model is swapping one letter for an `@` and hoping nobody notices. This is the lesson of the module compressed into one file: a config artifact with credentials in plaintext, on a service that transmits in plaintext, reachable with almost no effort. Telnet, for its part, dropped me into an unprivileged shell with nowhere to go, so the FTP find was the real prize.

---

## Lateral Movement: SMB

The `admin:ftp@dmin123` pair did not reuse cleanly against SSH, SFTP, or the local Telnet listener. It mattered for SMB, but not the way you would expect, because the module's actual pivot runs through the user `bob`.

A password attack against `bob` over SMB with NetExec and `rockyou.txt`:

```bash
nxc smb 10.129.42.254 -u bob -p /usr/share/wordlists/rockyou.txt
```

Worth keeping in the back pocket: `smbclient` threw permission errors querying `//10.129.42.254/users` directly, while NetExec negotiated SMB without complaint. When one SMB tool sulks, reach for another before assuming the share is locked down. They do not all speak the protocol the same way.

The intended shortcut is the module hint that *bob likes easy passwords*, which, in the grand tradition of bob, turned out to be an understatement. That points straight at the lab-default tier of guesses, and `Welcome1` landed:

```bash
nxc smb 10.129.42.254 -u bob -p 'Welcome1'
```

With `bob:Welcome1` confirmed, the share opened up and the flag was a directory listing away:

```bash
smbclient //10.129.42.254/users -U bob%Welcome1
smb: \> ls
smb: \> get flag.txt
smb: \> exit
```

```bash
$ cat flag.txt
dceece590f3284c3866305eb2473d099
```
*flag.txt — the stated objective.*

---

## The Part Nobody Asked For: passwords.txt

The flag was the objective, so most people grab it and disconnect. I listed the directory first, because the habit of looking around is worth more than the habit of finishing fast, and bob rewarded it handsomely. Sitting next to `flag.txt` was a file called `passwords.txt`. Not a single password. A *catalog*, helpfully sorted by service:

```bash
$ cat passwords.txt
Banking:
  bobby:Surfer1010!
Network:
  bob.smith@inlanefreight.local:Welcome123!
vCenter:
  root:B0b_the_m@n!-rootPa$$!
```
*passwords.txt — the part nobody asked for.*

Bob labeled these. Banking, network, vCenter, a tidy index of everywhere he matters. His threat model is "I'll delete this later," and later never comes.

The point past the comedy: the box's intended path ended at one SMB share, but the realistic impact did not. A single guessed password put me in reach of a domain account, an external banking login, and, the one that should make you wince, **vCenter root**. None of those belong to this box. That is how a foothold becomes an incident. The first credential is rarely the prize; it is the key to the drawer where the prizes are kept. Reused and stored credentials are how "we contained it to one host" quietly becomes "they had the whole virtualization layer."

Bob's password discipline is the joke. His filing system is the finding.

---

## What This Box Is Actually Teaching

Stripped of the tutorial framing, the takeaways are the ones that recur on real engagements:

- **Cleartext credentials in cleartext services.** A `login.txt` on an open FTP share sounds too easy to be real, right up until you find one on an actual network. Monitor public shares for credential-shaped files staged where they do not belong, and alert on them.
- **Kill legacy plaintext protocols.** FTP and Telnet have no business handling authentication. Route administrative access through SSH and disable the cleartext endpoints entirely, rather than leaving them up "just in case."
- **Predictable passwords are a vulnerability, not a quirk.** `Welcome1` clears most naive complexity checks (an uppercase letter, a digit, eight characters, technically compliant) and still sits near the top of every wordlist on Earth. A complexity checkbox that `Welcome1` passes is a checkbox doing nothing. Length and entropy requirements, plus rejection of seasonal and default patterns, do the actual work.
- **Stored, reused credentials turn a foothold into a breach.** `passwords.txt` is the whole argument for a password manager and for never letting one identity hold the keys to unrelated systems. Bob did everything wrong in one file so you do not have to.

The flag was captured, the encore beat the main act, and we are done here. On to the next one.
