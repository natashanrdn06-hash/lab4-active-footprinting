# Active Recon Lab Report

Individual VM lab submission. Add only observations collected from your own authorized lab.

## Assignment scope

- One VM target that you own or have permission to assess.
- Identify your own host address, prefix, and gateway/route.
- Discover hosts on the approved lab subnet.
- Run service/version detection on the authorized target.
- Explain observed ports, services, states, evidence, and uncertainty.

## Lab setup

Use an isolated VirtualBox Host-only network. Kali is the assessment VM; BlueMoon is the target VM. Confirm both VMs use the same Host-only network in VirtualBox before scanning. Do not use bridged networking.

## Steps

1. In Kali, record `ip -br addr` and `ip route`.
2. Confirm the assigned lab subnet and Kali interface from those outputs.
3. Run host discovery only on the approved lab subnet, explicitly using the lab interface:

   ```bash
   sudo nmap -sn -PR -n -e <LAB_INTERFACE> --reason <APPROVED_LAB_CIDR>
   ```

4. Identify BlueMoon's IP from the discovery output and verify it against BlueMoon's VirtualBox MAC address if available.
5. Run service/version detection only against that confirmed target:

   ```bash
   nmap -sV -n <BLUEMOON_IP>
   ```

6. Save your terminal outputs and take screenshots. Fill in `REPORT.md` with your actual results.

## GitHub

Create a private repository if required by your course. This local folder is already a Git repository on branch `main`. After completing the report, create an empty GitHub repository, then connect and push it using the URL GitHub provides:

```powershell
git add .
git commit -m "Complete active recon lab report"
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

Do not add VM disk images, credentials, tokens, or results from someone else's lab.
