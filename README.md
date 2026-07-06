# Linux Firewall Configuration using UFW

## Objective

Configure and test firewall rules on a Linux system using UFW (Uncomplicated Firewall).

## Tools Used

- Kali Linux
- UFW (Uncomplicated Firewall)
- Nmap

## Steps Performed

1. Checked the current UFW firewall status.
2. Verified that the firewall was active.
3. Added a firewall rule to block port 23 (Telnet).
4. Verified the firewall rules.
5. Tested the blocked port using Nmap.
6. Removed the test firewall rule.
7. Verified the final firewall configuration.

## Commands Used

```bash
sudo ufw status
sudo ufw status numbered
sudo ufw deny 23
nmap -p 23 localhost
sudo ufw delete deny 23
sudo ufw status
```

## Results

- The firewall was active.
- Port 23 was successfully blocked.
- Nmap confirmed that port 23 was not accessible.
- The firewall rule was removed after testing.

## Learning Outcome

- Learned how to configure firewall rules using UFW.
- Understood how to block and allow network ports.
- Learned how to verify firewall rules using Nmap.
