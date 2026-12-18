# Lab 1: Network Traffice Analysis and Attack Detection

## Objective
The goal of this labe is to see what normal and malicious traffic
looks like on the wire, and compare what network-level tools (Wireshark)
and host-level tools (Wazuh) each catch.  

## Environment
- Kali Linux (attacker) - 10.10.10.10
- Windows 11 (target) - 10.10.10.20
- Wazuh (Siem) - 10.10.10.30
- Tools used: Wireshark, Nmap, netexec

## Steps and Findings

### 1. Baseline ICMP capture
With this first part of the lab I wanted to capture just some basic traffic
between the Kali VM terminal and the Windows VM. I opened up wireshark on 
the Kali VM and opened the correct interface to watch the capture happen.
I then went back to the terminal and pinged the windows VM and once completed
I stopped the capture and searched in the wireshark filter bar to look for 
icmp and looked at the source and destintion addresses and the TTL. 
This shows how to use wireshark to read packet layers and also how to use
display filters. 
![ICMP capture](screenshots/filtered_icmp_ping.png)

### 2. Cleartext HTTP traffic
The next thing I did was use a Kali terminal to start a python3 server.
I went on the Windows VM and typed in a browser http://10.10.10.10 and
was able to get in. I then went on wireshark and filtered out http and
then went to look at the TCP stream. I then was able to read the full
request and response in plain text.
With this part of the lab it is easy to see why HTTP,Telnet, and FTP are 
looked at as insecure, and why the encrypted replacements were needed (HTTPS,
SSH,FTPS/SFTP).
![TCP capture](screenshots/TCP_conversations.png)
![TCP capture](screenshots/TCP_Stream.png)

### 3. Port scan detection
I next attempted to use wireshark to try and detect a port scan. I started
a fresh capture on wireshark and then had to go over the Windows VM to turn
off the firewall completely in powershell. I then got back onto the Kali VM
terminal and performed an nmap scan of the IP for the Windows VM. After the
detection was completed I stopped the capture and used the filter (tcp.flags.syn == 1 && tcp.flags.ack == 0)
I was able to see what services are running and what ports they are running on.
When the firewall is on I would see less ports and only the ones that are left
open. This is a basic skill to see what ports are open when they are not supposed
to be and also any possible attack vectors there could be. 
![Port scan](screenshots/Port_scan_Syn_Filtered.png)

### 4. Brute-force detection
The last part of this lab I attempted a brute force password attack on the
Windows VM. I made small password list to be used on the Kali VM. I then disabled
the firewall once more an attempted the attack with netexec and was able to confirm the
attack was successful. I was able to find the attack on wireshark when filtering
with SMB2 which showed the login attempts. I was also able to see the attempts on
Wazuh when I looked at the threat hunting dashboard. 
This helps show what an attack could look with with the many failed logins on 
both a SIEM and wireshark when coming from a single source in a small window. 
![SMB capture](screenshots/SMB_search.png)

## Key Takeaways
- Reading raw packets in Wireshark (Ethernet/IP/ICMP layers) makes abstract networking concepts concrete - you can see exactly what a "TTL" or "Syn flag" actually looks like on the wire, not just define it.
- Cleartext protocols like HTTP expose everything in a request/response, readable with a simple "Follow TCP Stream." This is a direct, visual reason to prefer HTTPS, SSH, and other encrypted alternatives — not just a rule to memorize.
- A port scan has a distinct signature: one source sending SYN packets to many destination ports in a short window, with no completed handshake. This pattern is what IDS/IPS tools and analysts actually look for.
- Firewalls change scan results, not just block traffic outright — ports that showed "open" with the Windows firewall off showed "filtered" with it on, which is a more defensive posture than it first appears.
- Brute-force attempts leave a clear fingerprint: many failed logons (Event ID 4625) from a single source in a short time period, visible both in packet captures and in host logs — this dual visibility is exactly why SOCs run both network and host-based monitoring.
- Modern Windows ships real, default-enabled defenses against brute force. Windows 11 24H2's SMB authentication rate limiter added a 2-second delay per failed NTLM attempt, which defeated my initial brute-force tooling entirely until I identified and temporarily disabled it. This was a more realistic and valuable finding than a clean brute-force run would have been — it's a live example of defense-in-depth working as intended.



## Challenges / Troubleshooting
**SMB brute force failed with "invalid reply" (Hydra).**
Hydra's `smb` module only supports SMBv1, which Windows 10/11 disables by default. Switched to `netexec` (and briefly `crackmapexec`), which support modern SMB.

**Tried pivoting to RDP, blocked by Windows edition.**
`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` failed because the target is Windows 10/11 **Home**, which cannot act as an RDP host — that's a Pro/Enterprise-only feature, not a setting that can be toggled on. Abandoned RDP as a target.

**Tried WinRM, discovered Hydra doesn't support it.**
`hydra ... winrm` returned "Unknown service: winrm" — Hydra never had a WinRM module. This was a dead end regardless of configuration.

**WinRM setup also hit a firewall profile issue.**
`Set-WSManQuickConfig` failed because the labnet network adapter was categorized as "Public," and WinRM refuses to open firewall exceptions on that profile. Fixed by setting the adapter to "Private" with `Set-NetConnectionProfile`. (Ultimately moot once WinRM was dropped, but useful to know for future exercises.)

**Returned to SMB with the right tooling, got NETBIOS timeouts.**
Both `crackmapexec` and `netexec` returned consistent NETBIOS connection timeouts on every login attempt, despite successfully connecting for an initial OS banner grab. Since two independent tools failed identically, the issue pointed to the target's behavior rather than the tools. Traced to Windows 11 24H2's SMB authentication rate limiter, which inserts a 2-second delay per failed NTLM attempt — longer than the tools' default connection timeout. Confirmed with `Get-SmbServerConfiguration`, temporarily disabled with `Set-SmbServerConfiguration -InvalidAuthenticationDelayTimeInMs 0`, then restored afterward.
