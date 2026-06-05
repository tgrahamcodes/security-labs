# There is No Place Like 127.0.0.1

## Building a Home SOC From Bare Metal Up

**Author:** Tom Graham
**Platform:** Parrot Security OS (bare metal) hosting an Ubuntu Server 22.04 VM
**Stack:** Wazuh, Netdata, Sysmon, OpenWrt, VMware Workstation Pro
**Series:** Security Research Portfolio — tgraham.dev

**Disclaimer:** Every device in this writeup is mine, sitting in my home, on a network I control. Nothing here is pointed at anything I do not own. The only thing under attack in this lab is my own free time.

---

## Overview

Every other lab in this portfolio is something I *did*. This one is the place I did it in.

Before you can write a convincing "I popped a domain controller" writeup, the domain controller, the attacker box, the network it all rides on, and ideally something quietly watching the whole mess have to exist somewhere. For a while that somewhere was "whatever VM I spun up that afternoon and deleted by Friday." That stops being good enough the moment you want to actually *detect* the attacks instead of just running them.

So I built a SOC. A real one, small but real, out of the hardware already sitting in the room: a router, a desktop, and a laptop, plus the VMs riding on top of them. The desktop runs everything. The router feeds it logs. The endpoints report in like good little agents. And in the middle sits Wazuh, watching all of it and occasionally yelling about things that turn out to be the kernel being dramatic.

This is the writeup for the environment that makes every other writeup possible. It is, in the most literal sense, a lab built to do labs.

There really is no place like 127.0.0.1.

---

## The Cast

| Host | Role | OS | Address |
|------|------|----|---------|
| Parrot (bare metal) | SOC host / VM hypervisor / attacker / Wazuh agent | Parrot Security OS | 192.168.8.118 |
| Ubuntu Server (VM) | Wazuh manager, indexer, dashboard | Ubuntu Server 22.04 | 192.168.8.238 |
| "tom" | Endpoint / Wazuh agent | macOS (M1) | 192.168.8.184 |
| DC01 | Domain controller (`corp.local`) / Wazuh agent | Windows Server 2025 | 192.168.8.10 |
| DESKTOP42 | Domain workstation / Wazuh agent | Windows 11 Pro | 192.168.8.11 |
| Neptune | Edge router, log source, Netdata host | OpenWrt | 192.168.8.1 |

The Ubuntu Server box is a VM living inside VMware Workstation Pro on the Parrot desktop. That detail matters more than it looks, and we will get to why a virtual machine forced me to go fight my own power settings.

![SOC architecture — Parrot desktop hosting the Wazuh manager VM plus the two Windows VMs, the Mac reporting in, and Neptune forwarding syslog from the edge](screenshots/soc-lab-architecture.svg)

---

## Step Zero: Pin Everything Down

Before a single log moves, addresses have to stop moving.

The router was bound from the start, so that one took care of itself. Everything else was a problem waiting to happen. My Ubuntu Server VM landed on `192.168.8.238` by way of DHCP rolling the dice, and by the time I noticed I already had scripts, cronjobs, and a frankly embarrassing amount of muscle memory all assuming that address. Letting it drift would have quietly broken half of them at the worst possible moment, which is the only moment things ever break.

So I reserved it. The server, both workstations, the domain controller, and the phone all got pinned, either to fixed leases on the router or to static addresses inside the box. The DC especially has no choice in the matter, since it is also the domain's DNS server and a DNS server that wanders is not a DNS server. Important if you have anything at all that relies on a host staying where you left it, and I had a lot.

Everything that matters now lives at a known address: the Wazuh manager at `.238`, the Mac at `.184`, the Parrot attacker at `.118`, the workstation at `.11`, and the DC at `.10`. The two `00:0C:29:` MACs give the VMware VMs away; the rest are bare metal and phones. Nothing moves unless I move it.

![OpenWrt static leases — every host in the lab pinned to a fixed address](screenshots/soc-lab-dhcp-leases.png)

---

## Neptune Gets a Makeover

The router is named Neptune and it runs OpenWrt, because the stock firmware on most consumer routers is a security incident with a web UI.

I also could not leave the LuCI login screen alone. The default theme is fine in the way hospital lighting is fine. So Neptune now greets me with a Catppuccin Frappé skin, a fjord, and a boat, because if I am going to log into this thing constantly I would like it to be pleasant about it. None of this makes the network more secure. All of it makes me more likely to actually look at the router instead of avoiding it, which, in a roundabout way, does.

![Neptune custom LuCI login skin](screenshots/soc-lab-router-rice.png)

Underneath the paint, Neptune is doing real work. banIP is running on nftables, watching the logs for failed logins across dropbear, LuCI, SSH, OpenVPN, and AdGuard, and auto-banning the source the moment someone starts knocking. DNS query logging is on and pointed at the daemon facility. The WAN zone logs its drops, rate-limited so a port scan informs me without burying the indexer. None of this is exotic, but it is the difference between a router and a sensor.

![Neptune status dashboard](screenshots/soc-lab-router-homepage.png)

---

## How Is the Router *Feeling*? Netdata.

Two different questions get asked about this network, and they are not the same question.

The first is **"is the hardware okay?"** That is Netdata's job. It runs on Neptune as a Docker container and gives me real-time host telemetry for the router: CPU, memory, throughput per interface, running processes, all of it, all read-only from the host namespace. It is the dashboard I glance at when something feels slow.

Getting Docker onto this router was its own small adventure, which is the polite word for it. The MT6000's kernel is missing the bits Docker normally leans on for container networking, so Netdata runs with host networking as the workaround, binding straight onto the router's own address. It works. It took a few attempts to get there, but it works.

Because it runs with host networking and the right mounts (`/proc`, `/sys`, and `/etc/os-release` bound in read-only), Netdata is genuinely seeing *the router*, not some isolated container's view of nothing. Real CPU, real interfaces, real processes.

> **[ IMAGE PLACEHOLDER: Netdata Docker container on Neptune — `docker ps` / container config ]**

> **[ IMAGE PLACEHOLDER: Netdata live dashboard — router CPU / network throughput ]**

---

## How Is the *Security* Doing? Wazuh.

The second question is **"is anything trying to ruin my day?"** That one is Wazuh's, and it lives on the Ubuntu Server VM: manager, indexer, indexer-performance-analyzer, and dashboard, the full stack.

A reasonable person asks at this point: why not just shove the Netdata data into Wazuh too and have one screen? Because Netdata and Wazuh do not speak the same language, and forcing them to is the kind of decision you regret in writing later. Netdata produces *metrics*, numeric time-series like CPU percentage and throughput. Wazuh ingests *logs and events*, text records it runs through decoders and rules. There is no clean way to pour metrics into Wazuh, and even if there were, you would end up with a worse copy of a Netdata graph living inside a tool that has no idea what to do with it.

So they stay separate, on purpose. Netdata answers "is it healthy." Wazuh answers "is it under attack." Different layer, different tool, different pane. The router's health monitoring stays out at the edge where the router is, and Wazuh sits inside doing correlation on the hosts it can actually reach. There is a second reason for that placement, too: Wazuh lives *behind* the router, deeper in the network than the device most exposed to the outside world. Keeping them apart is not laziness. It is just knowing what each one is for, and where each one belongs.

![Wazuh login](screenshots/soc-lab-wazuh-open.png)

---

## The Agents

Wazuh sees the endpoints through agents. Five of them report in: the Parrot desktop, the Mac, the two Windows boxes, and the domain controller. All active, all on the same flat subnet, all talking to the manager at `192.168.8.238` over the agent ports.

![Wazuh agents overview — five active across Linux, macOS, and Windows](screenshots/soc-lab-wazuh-homepage.png)

The Ubuntu Server hosting the manager does not currently run an agent on itself. It fought me, I had a SOC to finish, and a manager that does not monitor its own host is a normal enough setup that I was comfortable leaving it as a known gap rather than a fake checkmark. It goes back on the list. Honest beats tidy.

### File Integrity Monitoring on the Mac

On "tom," syscheck watches for files changing where files have no business changing. If something is added, modified, or quietly swapped under me, FIM catches the event with the path and the before-and-after hash, and ships it to the manager.

> **[ IMAGE PLACEHOLDER: triggered FIM / syscheck event on the Mac — path + hash change ]**

### Security Configuration Assessment

SCA grades the Mac against a policy baseline, loading the macOS profiles, and tells me where the box is and is not behaving. The score is the headline. The interesting part is always the failed checks, which are a to-do list pretending to be a report card.

> **[ IMAGE PLACEHOLDER: SCA scorecard for the Mac ]**

### A Lynis Scan That Reports In

The Mac also runs Lynis on a cron, auditing itself on a schedule, and the results feed back to Wazuh alongside everything else. The endpoint quietly grades itself overnight and leaves the homework on the manager's desk by morning. Real-time detection rules catch what is happening *now*; the Lynis cron is the slow, scheduled second opinion on how the box is holding up over time.

### Teaching the Manager to Read rkhunter, Lynis, and ClamAV

The manager box does not run a Wazuh agent on itself yet, but it does run three security tools locally — rkhunter, Lynis, and ClamAV — and there is no reason their findings should die in a logfile nobody reads. So I pointed the manager's own logcollector at them. A `localfile` block per tool is enough to get the raw lines flowing; the work was in making Wazuh say something *useful* about them once they arrived.

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/rkhunter.log</location>
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/lynis.log</location>
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/clamav/clamav.log</location>
</localfile>
```

![The three security tools wired into the manager's logcollector, and the alerts they produce](screenshots/soc-lab-rules-log-injest.png)

Getting the lines in is the easy half. The interesting half is that out of the box, these three are either silent or impossibly loud, and neither is what you want.

**ClamAV** was the satisfying one. ClamAV already has a stock Wazuh decoder, so a detection comes through on its own — at level 8, parsed from the daemon's events on the journal. Level 8 is a perfectly reasonable "huh, a virus" and a perfectly easy thing to scroll past at two in the morning. A malware detection on a box I own should not be a thing I *scroll past*. So I wrote a rule that watches the scan log directly and escalates any `FOUND` to level 12, the same tier as a Kerberoast or a `/etc/shadow` edit, because a live malware hit and a credential attack deserve the same adrenaline. I proved it with the EICAR test string — the harmless industry-standard fake signature — and watched both fire at once: the stock decoder's level 8 from the journal, and my level 12 from the logfile. Belt and suspenders, with the suspenders set to yell.

```xml
<rule id="100301" level="12">
  <match>FOUND</match>
  <location>/var/log/clamav/clamav.log</location>
  <description>ClamAV: Malware detected in scan log</description>
  <group>virus,pci_dss_10.6.1,</group>
</rule>
```

**Lynis** was the opposite problem: too eager. A single audit produced zero warnings and forty-five suggestions, and a SOC that throws forty-five medium-priority alerts every time a box audits itself is a SOC you stop looking at by Thursday. The fix is triage built into the rule, not bolted on after. Warnings — the actual *findings* — fire at level 9, loud enough to notice and rare enough to mean something. Suggestions — the hardening backlog, the "you could also" pile — drop to level 3, logged and searchable but sitting quietly below the threshold that interrupts anyone. Alert on the signal, archive the noise. That distinction is the whole job; a tool that cannot tell the two apart is just a louder logfile.

**rkhunter** taught the lesson it always teaches, which is that the analyst is the detection. On its first scheduled run it flagged a change to `/etc/passwd` and raised a warning, which is exactly what it is supposed to do and exactly the kind of alert that gets reflexively dismissed. So I treated it like a real one: pulled the log, read what actually changed, and confirmed it lined up with package installs I had done myself that day. Authorized change, benign. *Then* I re-baselined with `--propupd` to bless the new known-good state — and not a second before, because re-baselining first and reading second is how you cheerfully sign off on the thing that just rooted you. rkhunter does not detect rootkits so much as detect *change*; deciding whether a change is yours is the part with my name on it.

Three tools, three completely different shapes of wrong out of the box — too quiet, too loud, and "technically correct but easily ignored" — and three different rule-level decisions to fix each. That is the unglamorous middle of detection engineering: not writing the clever rule that catches the exotic attack, but tuning the boring sources so the dashboard is worth looking at on a normal day.

### Sysmon on the Windows Boxes

Out of the box, a Windows Wazuh agent ships the Security, System, and Application event logs. Useful, but thin. The good stuff, the process trees, the network connections, the registry writes, comes from Sysmon. Both DC01 and DESKTOP42 run Sysmon with Olaf Hartong's modular config, which has the pleasant side effect of tagging every event with the MITRE ATT&CK technique it maps to. The agent reads the Sysmon channel right alongside the Security log and ships both. When an attack runs later in this writeup, that ATT&CK tagging is why it shows up labeled rather than as a wall of raw event IDs.

---

## Getting the Router's Logs Into Wazuh

Neptune does not get a Wazuh agent. It is an OpenWrt router, it runs BusyBox, and it is not going to. What it *can* do is talk syslog, so that is the road in.

The router forwards its system log straight to the manager over syslog, and the manager listens for it. Three lines of UCI on Neptune point logd at the Ubuntu Server VM:

```sh
uci set system.@system[0].log_ip='192.168.8.238'
uci set system.@system[0].log_port='514'
uci set system.@system[0].log_proto='udp'
uci commit system
/etc/init.d/log restart
```

And the payoff is immediate. With the manager tailing its alerts log, the router's events come through, get run against the rules, and land as real Wazuh alerts. Authentication events, sudo activity, login sessions, each one tagged with a rule ID and mapped against compliance frameworks like PCI-DSS, GDPR, and HIPAA without me asking nicely. The pipeline runs router to syslog to Wazuh, end to end, and the proof is sitting right there in `alerts.log`.

![OpenWrt syslog forwarding configured, Wazuh alerts firing on the right](screenshots/soc-lab-owrt-ubuntu-server.png)

---

## The Part Where the Clock Lied

Here is the kind of thing a SOC is actually for, and it is not always a hacker.

Netdata lit up with a `system_clock_sync_state` warning on Neptune, which sounds alarming right up until you remember it is a router. I checked it anyway, because "probably nothing" is exactly how you end up with logs timestamped in 1970 and a correlation engine that thinks Tuesday happened before Monday.

So I asked the router what time it thought it was:

```sh
date
uci show system | grep -i ntp
logread | grep -i ntp
```

The clock was correct. NTP was already pointed at the OpenWrt pool. `logread` had nothing to say about it. So the time is fine. The catch is that the GL-MT6000 has no real-time clock, no little battery keeping time while it is powered off, so every boot it wakes up with no idea what year it is, NTP corrects it, and in the gaps between adjustments the kernel briefly admits it is not *totally* sure it is synced. Netdata sees that flicker and raises its hand.

False positive. Nothing to fix. But it is the right thing to chase down, because a router with a genuinely bad clock poisons every timestamp it forwards to Wazuh, and in a SOC a lie about *when* is as bad as a lie about *what*. Thirty seconds to confirm the router was lying about being wrong rather than actually being wrong. Cheap insurance.

![Netdata clock-sync false positive](screenshots/soc-lab-netdata-time-error-main-page.png)

---

## Keeping the Lights On, the Hard Way

This is the part nobody warns you about, and I learned it the way everyone learns it.

The entire SOC depends on a VM staying alive on a desktop. If that desktop sleeps, suspends, or hibernates, the VM goes down with it, and a SOC that takes naps is not a SOC. I know this because at one point my machine helpfully went to sleep on its own, took the VM with it, corrupted the VM state, and locked the files. I am told this is character building. It did not feel like it.

So the desktop is now incapable of sleeping. Not "configured to discourage." Incapable. I went after this from three directions, because once was enough.

First, the services come up on boot whether I am watching or not:

```zsh
sudo systemctl enable wazuh-manager.service wazuh-indexer-performance-analyzer.service wazuh-dashboard.service wazuh-indexer.service
sudo systemctl enable vmware.service vmware-USBArbitrator.service
```

Then the VM itself gets its own systemd unit so it starts with the host and shuts down gracefully with it, instead of being yanked offline:

```ini
[Unit]
Description=Start Wazuh Ubuntu Server VM
After=network.target vmware.service

[Service]
Type=oneshot
RemainAfterExit=yes
User=tom
ExecStart=/usr/bin/vmrun start "/home/tom/vmware/Ubuntu Server 64-bit/Ubuntu Server 64-bit.vmx" nogui
ExecStop=/usr/bin/vmrun stop "/home/tom/vmware/Ubuntu Server 64-bit/Ubuntu Server 64-bit.vmx" soft

[Install]
WantedBy=multi-user.target
```

```zsh
sudo systemctl daemon-reload
sudo systemctl enable vm-wazuh.service
```

![vm-wazuh systemd unit](screenshots/soc-lab-no-sleep-ever.png)

I also told VMware in no uncertain terms not to suspend the guest on its own.

![VMware power options set to never suspend](screenshots/soc-lab-power-must-stay-on.png)

And then, for the host itself, I removed sleep as a concept entirely:

```sh
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Masking the targets means the system cannot reach them even if something politely asks. The desktop does not sleep because the desktop no longer knows how. Three layers, because I have already paid the tuition on losing VM data once and I am not enrolling again.

---

## Making It Earn Its Keep: Detection Engineering

A SOC that has never fired an alert is a screensaver. Wazuh ships with a huge default ruleset, but the defaults are general-purpose, and a lot of attacker behavior either does not alert at all or gets lost in the noise of normal traffic. So I wrote my own.

The custom ruleset lives in `local_rules.xml` and is built around the tooling and techniques from the rest of this portfolio, each rule mapped to what it is actually catching:

| Rule | Catches | Level |
|------|---------|-------|
| 100100 | Nmap execution | 10 |
| 100101 | Password cracking tool executed | 12 |
| 100102 | Wireless attack tool executed | 12 |
| 100103 | Metasploit execution | 12 |
| 100104 | MITM tool executed | 10 |
| 100105 | Sensitive file modified: `/etc/passwd` | 12 |
| 100106 | Sensitive file modified: `/etc/shadow` | 14 |
| 100107 | Access to `/root` directory | 10 |
| 100108 | Kernel module loaded/unloaded | 12 |
| 100109 | Exploitation tool executed | 10 |
| 100111 | Lynis security warning | 9 |
| 100112 | Lynis hardening suggestion | 3 |
| 100200 | Kerberoasting (TGS request for an SPN user account) | 12 |
| 100301 | ClamAV malware detection | 12 |

It is not a coincidence that this list reads like a table of contents for the other labs. The wireless lab's tooling, the exploit-dev lab's payloads, the AD lab's credential attacks, this is the SOC learning to recognize the things I already know how to do. Building the detection for an attack you understand from the offensive side is the whole point of going purple.

The rest of this section walks one of them all the way through.

---

## One Full Attack, Start to Finish: Kerberoasting

We already covered how to land a foothold like `jdoe` back in the AD attack lab, LLMNR, cracking, the usual rituals. No need to relive it. For the SOC's sake we will just assume `jdoe` is compromised and skip straight to the part where my own network is supposed to notice me Kerberoasting it.

### The attack

From Parrot, authenticated as `jdoe`, netexec asks the domain controller for a service ticket for any account with a registered SPN. The DC happily hands one over for `sqlservice`, encrypted with that account's password hash. This is the entire trick: any authenticated user can request the ticket, and the ticket can then be cracked offline, no further contact with the domain required.

Worth noting that the DC is a fully patched Server 2025 box with SMB signing enforced, so the older tooling could not even negotiate the connection. netexec handled it. Operating against modern defaults is the realistic version of this attack, not the lab-softened one.

![Kerberoasting against the hardened Server 2025 DC](screenshots/soc-lab-kerberoast2.png)

### The crack

The retrieved hash is `$krb5tgs$18$`, encryption type 18, which is AES256. Server 2025 defaults to AES rather than the old RC4, which makes this the quieter, harder-to-detect variant of the attack, and means it cracks under hashcat mode 19700 rather than the classic 13100. The password was in the wordlist, so it fell in about a second.

![Cracked: sqlservice recovered with hashcat mode 19700](screenshots/soc-lab-kerberoast.png)

### The detection

Here is where it gets interesting, and where the detection engineering actually earned its keep.

A Kerberos service ticket request is Windows Event 4769. The problem is that 4769 fires constantly during normal domain operation, every time any machine or user requests a ticket for anything. Vanilla Wazuh does not alert on it, and it should not, because alerting on every 4769 would be pure noise. So out of the box, my Kerberoast generated an event that arrived at the manager and sat there, unflagged, indistinguishable from the routine ticket traffic around it.

The fix is rule 100200, and the trick is in one field. The rule fires on 4769 only when the requested service account does *not* end in `$`, which is to say, when it is a real user account rather than a machine account. Machine accounts (`DC01$`, `DESKTOP42$`) request tickets all day and end in `$`; a TGS request for a *user* SPN like `sqlservice` is the Kerberoasting fingerprint. Filtering on that one detail turns a firehose of normal 4769s into a single, meaningful alert.

```xml
<group name="kerberos,attack,">
  <rule id="100200" level="12">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4769$</field>
    <field name="win.eventdata.serviceName" negate="yes">\$$</field>
    <field name="win.eventdata.ticketEncryptionType">^0x17$|^0x12$</field>
    <description>Possible Kerberoasting - TGS requested for SPN user account: $(win.eventdata.serviceName)</description>
    <mitre>
      <id>T1558.003</id>
    </mitre>
  </rule>
</group>
```

![Writing rule 100200 into local_rules.xml](screenshots/soc-lab-rules-kerberoas.png)

With the rule in place, I re-ran the roast and watched it land in real time, a level 12 alert naming `sqlservice` as the targeted account.

![Rule 100200 firing as the roast runs](screenshots/soc-lab-kerberoast-freakout.png)

The full event carries everything an analyst would want: the agent it came from (DC01), the source of the request (`192.168.8.118`, which is Parrot, the attacker), the targeted service account, and the AES256 encryption type. This is the raw material a real triage starts from.

![The Kerberoasting alert in the Wazuh dashboard](screenshots/soc-lab-wazuh-kerberoast-output.png)

And because the rule carries the MITRE mapping, the alert lands already classified as **T1558.003, Kerberoasting, under Credential Access**, sitting alongside the rest of the custom ruleset.

![Rule detail with ATT&CK mapping and the wider custom ruleset](screenshots/soc-lab-wazuh-mitre-output.png)

![ATT&CK technique view in Wazuh](screenshots/soc-lab-kerberoast-rule.png)

That is the whole loop. Attack executed against a hardened, modern domain controller, credential cracked offline, the event correctly distinguished from normal traffic by a rule I wrote, and the alert delivered to the dashboard already mapped to ATT&CK. Not "I installed Wazuh." Detection engineering, proven end to end.

---

## Where This Leaves Things

What exists right now is a working SOC built out of a router, a desktop, and a laptop, plus the VMs riding on top. Wazuh runs on a VM that physically cannot be put to sleep, watching five endpoints across Linux, macOS, and Windows, with file integrity monitoring, configuration assessment, scheduled Lynis audits, and Sysmon telemetry feeding in. The router forwards its logs over syslog and they land as compliance-tagged alerts. Netdata watches the router's health from the edge. A false positive got chased down and correctly dismissed. A custom detection ruleset turns attacker tooling and technique into labeled, ATT&CK-mapped alerts, and a full Kerberoast against a hardened Server 2025 domain controller was run, cracked, and caught.

It is not enterprise. It was never trying to be. It is a real detection environment I built, secured, and instrumented well enough to watch myself attack it, which is the entire point of every other lab in this portfolio.

And it is done. Not "done for now," not "done until I think of something" — the thing I set out to build exists, runs, and has already caught a real attack. The router is a sensor, the endpoints report in, the manager correlates, the custom rules fire, and the whole stack survives a reboot without me babysitting it. A lab built to do labs, finally finished enough to go do them.

### Someday, a Bigger Tier

There is a more ambitious version of this somewhere down the road — its own VLAN with a single permitted flow out to the manager, a credentialed vuln scan feeding findings straight into Wazuh, an agent finally running on the manager's own host, and an adversary-emulation framework pointed at the whole thing to measure exactly what this SOC catches and what quietly walks past it. That is a real project, a whole additional tier of defense and instrumentation, and it is honestly *months* out. The detections are written; the next phase is grading them, and grading takes a different kind of patience than building.

So that is not a cliffhanger. It is a someday. For now the defense stands on its own, and the only thing it is waiting on is me having a free weekend that does not get eaten by a font config.

There is no place like 127.0.0.1 — and now there is something living there worth coming home to. It does not sleep, it does not forget, and it has notably better uptime than I do.
