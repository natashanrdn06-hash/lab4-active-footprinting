# Active Recon — Individual VM Lab

**Name:** [Your name]  
**Class:** [Class / section]  
**Date/time:** 2026-12-06; Kali displayed `-05:00` for `date -Is` and `EST` in Nmap output

## Part 1 — Lab setup

- **Attacker VM:** Kali Linux 2025.3 VirtualBox image
- **Target VM:** BlueMoon (local vulnerable VM)
- **Hypervisor:** Oracle VirtualBox
- **Authorization:** Self-contained lab VMs on a VirtualBox Host-only network
- **Host-only network:** `VirtualBox Host-Only Ethernet Adapter`; both VM screenshots show this network selected
- **Evidence:** VirtualBox network settings and Kali terminal screenshots (add your screenshots under `screenshots/`)

### Kali address and route

Commands used:

```bash
date -Is
ip -br addr
ip route
```

Observed in the submitted screenshots:

- `eth0`: `10.0.2.15/24` (NAT)
- `eth1`: `192.168.56.101/24` (Host-only lab interface)
- Default route: via `10.0.2.2` on `eth0`
- Connected lab route: `192.168.56.0/24` on `eth1`

## Part 2 — Own host and discovered hosts

Host discovery command:

```bash
sudo nmap -sn -PR -n -e eth1 --reason -oN evidence/host-discovery.txt 192.168.56.0/24
```

Nmap 7.95 reported 3 hosts up among 256 addresses on 2026-12-06 at 10:16 EST.

| Host IP | MAC address | Evidence and interpretation |
|---|---|---|
| `192.168.56.1` | `0A:00:27:00:00:0E` | ARP response; identity not confirmed |
| `192.168.56.100` | `08:00:27:65:42:8A` | ARP response; identity not confirmed |
| `192.168.56.103` | `08:00:27:67:36:E8` | MAC matches BlueMoon's VirtualBox Adapter 1 screenshot; identified as BlueMoon with high confidence |

The scan identified BlueMoon at `192.168.56.103`. The other two ARP responders were not identified, so no follow-up scan is reported for them. Kali's own lab address was `192.168.56.101`; it was not the target.

## Part 3 — Services and interpretation

The first service-scan attempt used `192.168.56.101`, which is Kali's own `eth1` address, not BlueMoon. Nmap reported “Host seems down,” so that attempt did not provide target service results. I corrected the target using the MAC match from host discovery.

Corrected command:

```bash
nmap -sV -n -e eth1 -oN evidence/bluemoon-services.txt 192.168.56.103
```

Nmap 7.95 reported BlueMoon up at `192.168.56.103` on 2026-12-06 at 10:19 EST. It reported 3 open TCP ports and 997 other tested TCP ports closed (`reset`).

| Port/protocol | State | Service/version reported by Nmap | Interpretation and uncertainty |
|---|---|---|---|
| `21/tcp` | Open | FTP — `vsftpd 3.0.3` | FTP service responded; version is a remote fingerprint, not proof of patch status |
| `22/tcp` | Open | SSH — `OpenSSH 7.9p1 Debian 10+deb10u2` (protocol 2.0) | SSH service responded; version is a remote fingerprint, not proof of patch status |
| `80/tcp` | Open | HTTP — `Apache httpd 2.4.38 ((Debian))` | HTTP service responded; version is a remote fingerprint, not proof of patch status |

Nmap also reported `Service Info: OSs: Unix, Linux` and a Linux kernel CPE. Treat this as a service-derived OS hint, not independent verification of the target operating system. These results describe the services observed from Kali on the host-only segment at scan time; they do not establish whether any service is vulnerable.

## Part 4 — Limitations and risks

- Host discovery is a snapshot and may miss offline or non-responsive hosts.
- The host-only subnet had two other responders whose identities were not verified; they were not selected as targets.
- Nmap reported the 997 other tested TCP ports as closed because the target reset the connection attempts. This does not describe UDP ports or TCP ports outside the scan's tested set.
- Service/version detection can be incomplete or misleading and does not prove patch status or vulnerability.
- Results apply to the interfaces, subnet, target, and time tested.

## Summary

In an isolated VirtualBox Host-only lab, Kali at `192.168.56.101` discovered BlueMoon at `192.168.56.103`. The target's MAC address matched its VirtualBox adapter settings. Nmap reported FTP on TCP 21, SSH on TCP 22, and HTTP on TCP 80; 997 other tested TCP ports were closed. The product/version and OS details are remote fingerprint hints, so host-side package data would be needed to confirm exact versions and patch status.

## Evidence files

| File | Evidence |
|---|---|
| `screenshots/01-kali-host-only-network.png` | Kali VM adapter configured on the VirtualBox Host-only network |
| `screenshots/02-bluemoon-host-only-network.png` | BlueMoon adapter on the same Host-only network; target MAC address |
| `screenshots/03-kali-address-and-route.png` | Kali address, interface, route, and timestamp |
| `screenshots/04-host-discovery.png` | Nmap ARP discovery of three responding hosts; BlueMoon identified at `.103` by MAC |
| `screenshots/05-initial-scan-wrong-ip.png` | Initial attempt against Kali's own `.101` address; no target results |
| `screenshots/06-bluemoon-services.png` | Successful service/version scan of BlueMoon at `.103` |
## Evidence checklist

- [x] Kali address and route recorded from the VM.
- [x] Approved lab subnet discovered through `eth1`.
- [x] BlueMoon IP identified by matching its VM MAC address.
- [x] BlueMoon service/version scan output recorded.
- [ ] Copy the screenshots into `screenshots/` and add them to the Git repository.
- [ ] Add the saved Nmap text output files from Kali if your instructor wants raw output.
- [ ] Confirm name and class fields before submission.

