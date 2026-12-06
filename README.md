# IKB21403 Vulnerability Analysis | Active Recon Report

**Week 5 · Individual VM lab**  
**Name:** [Your name] · **Class:** [Your class / section]  
**Date:** 6 December 2026

## Objective and scope

This lab documents active reconnaissance of one vulnerable VM that I own and run locally. Kali Linux was the assessment VM and BlueMoon was the target. Both were connected to the same VirtualBox Host-only network. I used host discovery on the lab subnet and service/version detection only on the BlueMoon address verified by its VirtualBox MAC address. I did not perform exploitation.

## 1. Lab setup and Kali network

The VirtualBox settings show Kali and BlueMoon attached to the `VirtualBox Host-Only Ethernet Adapter` network. BlueMoon's MAC address is `08:00:27:67:36:E8`.

![Kali VirtualBox network adapter settings](screenshots/01-kali-host-only-network.png)

*Figure 1. Kali VirtualBox network adapter settings for the isolated lab network.*

![BlueMoon VirtualBox network adapter settings](screenshots/02-bluemoon-host-only-network.png)

*Figure 2. BlueMoon's Adapter 1 on the same host-only network; MAC address used to confirm the target.*

I recorded the Kali interface addresses and routing table before scanning:

```bash
date -Is
ip -br addr
ip route
```

The output showed Kali's `eth1` at `192.168.56.101/24`, with the connected lab route `192.168.56.0/24` on `eth1`. Kali also had `eth0` at `10.0.2.15/24` and a default route via `10.0.2.2` on `eth0`. I bound the lab scans to `eth1`.

![Kali address and route output](screenshots/03-kali-address-and-route.png)

*Figure 3. Kali's timestamp, interface addresses, and routes before discovery.*

## 2. Host discovery

I used ARP discovery on the host-only lab subnet. The subnet and interface were taken from Kali's route table.

```bash
sudo nmap -sn -PR -n -e eth1 --reason -oN evidence/host-discovery.txt 192.168.56.0/24
```

Nmap 7.95 reported three responding hosts among 256 addresses at 10:16 EST. I identified BlueMoon at `192.168.56.103` because its responding MAC address exactly matched the MAC shown in its VirtualBox settings. I did not select the other responders for follow-up scans because their identities were not confirmed.

| Host IP | MAC address | Interpretation |
|---|---|---|
| `192.168.56.1` | `0A:00:27:00:00:0E` | ARP response; identity not confirmed |
| `192.168.56.100` | `08:00:27:65:42:8A` | ARP response; identity not confirmed |
| `192.168.56.103` | `08:00:27:67:36:E8` | BlueMoon; MAC matches its VirtualBox settings |

![Nmap host discovery output](screenshots/04-host-discovery.png)

*Figure 4. ARP discovery results; the `.103` MAC matches BlueMoon.*

## 3. Service and version detection

My first service scan mistakenly targeted `192.168.56.101`, which is Kali's own `eth1` address. Nmap returned “Host seems down”; that attempt did not produce BlueMoon results. I used the MAC match from host discovery to correct the target to `192.168.56.103`.

```bash
nmap -sV -n -e eth1 -oN evidence/bluemoon-services.txt 192.168.56.103
```

Nmap 7.95 reported BlueMoon up at 10:19 EST. It identified three open TCP ports and 997 other tested TCP ports as closed (`reset`).

| Port/protocol | State | Service/version reported by Nmap | Interpretation |
|---|---|---|---|
| `21/tcp` | Open | FTP — `vsftpd 3.0.3` | FTP service responded; version is a remote fingerprint |
| `22/tcp` | Open | SSH — `OpenSSH 7.9p1 Debian 10+deb10u2` (protocol 2.0) | SSH service responded; version is a remote fingerprint |
| `80/tcp` | Open | HTTP — `Apache httpd 2.4.38 ((Debian))` | HTTP service responded; version is a remote fingerprint |

Nmap also reported a Unix/Linux service hint and a Linux kernel CPE. These are service-derived clues, not independent OS verification. Version strings do not establish package revision, patch status, or vulnerability status.

![Initial Nmap attempt against Kali's own address](screenshots/05-initial-scan-wrong-ip.png)

*Figure 5. Initial attempt targeted Kali at `.101`, so it did not provide BlueMoon service results.*

![Successful Nmap service/version scan of BlueMoon](screenshots/06-bluemoon-services.png)

*Figure 6. Corrected scan of BlueMoon at `.103`, showing FTP, SSH, and HTTP.*

## 4. Limitations and risks

- Host discovery is a snapshot; offline or non-responsive systems may not appear.
- Two other hosts responded on the host-only subnet, but their identities were not confirmed and they were not selected for follow-up.
- The service scan describes TCP ports tested from Kali at that time. It does not describe UDP ports or TCP ports outside the scan's tested set.
- Port states can depend on filtering and the scan vantage point.
- Nmap's service/version and OS hints can be incomplete or customised. They do not prove patch status or the presence of a vulnerability.
- Active probes can create logs on the target; the scans were limited to my lab subnet and verified BlueMoon target.

## Conclusion

From Kali at `192.168.56.101`, I discovered BlueMoon at `192.168.56.103` on the isolated host-only network and verified it by MAC address. Nmap reported open FTP, SSH, and HTTP services on TCP ports 21, 22, and 80. The service/version and OS details are remote fingerprint hints; confirming exact installed versions or patch status would require checking the target itself.

## Evidence files

- `screenshots/01-kali-host-only-network.png`
- `screenshots/02-bluemoon-host-only-network.png`
- `screenshots/03-kali-address-and-route.png`
- `screenshots/04-host-discovery.png`
- `screenshots/05-initial-scan-wrong-ip.png`
- `screenshots/06-bluemoon-services.png`

Raw Nmap output files are in Kali's `evidence/` directory and can be added if required by the instructor.
