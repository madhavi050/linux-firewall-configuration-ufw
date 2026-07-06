# Firewall Configuration Report

## Tool Used

UFW (Uncomplicated Firewall)

## Operating System

Kali Linux

## Firewall Status

The firewall was already active with the following default policy:

- Incoming: Deny
- Outgoing: Allow
- Routed: Disabled

## Configuration Performed

### Blocked Port

Port 23 (Telnet)

Command:

```bash
sudo ufw deny 23
```

### Verification

Firewall rules were verified using:

```bash
sudo ufw status numbered
```

### Testing

The firewall rule was tested using Nmap:

```bash
nmap -p 23 localhost
```

The scan confirmed that port 23 was not accessible.

### Cleanup

The temporary firewall rule was removed using:

```bash
sudo ufw delete deny 23
```

## Conclusion

The firewall successfully blocked Telnet traffic on port 23. The rule was verified using UFW and tested with Nmap. After testing, the rule was removed to restore the original firewall configuration.
