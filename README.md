# Born2beroot

![Type](https://img.shields.io/badge/type-SysAdmin-orange) ![Stack](https://img.shields.io/badge/stack-Linux%20%7C%20LVM%20%7C%20SSH-lightgrey)

A minimal, headless Linux server built inside a virtual machine and hardened by hand. There is no application code — the repository tracks the signature of the virtual disk (`signature.txt`), which certifies the VM's state.

## Server architecture

```mermaid
flowchart TD
    subgraph HOST["Host machine"]
        subgraph VM["Virtual machine — no GUI"]
            subgraph DISK["Encrypted disk (LUKS)"]
                LVM["LVM volumes<br/>root · swap · home"]
            end
            OS["Minimal Linux server"]
            SSHD["SSH daemon<br/>port 4242<br/>root login denied"]
            FW["Firewall (UFW)<br/>only port 4242 open"]
            SUDO["Hardened sudo<br/>limited retries · logged to<br/>/var/log/sudo/ · TTY required"]
            PWD["Password policy<br/>expiry · length ≥ 10 ·<br/>complexity rules (PAM)"]
            MON["monitoring.sh<br/>broadcast via wall<br/>every 10 min (cron)"]
        end
    end
    ADMIN((admin)) -- "ssh -p 4242" --> SSHD
    SSHD --> OS
    FW -.protects.-> OS
    MON -.reports.-> ADMIN
```

## Configuration

| Area | Setup |
|---|---|
| Partitioning | encrypted partitions managed with LVM |
| SSH | port 4242 only, root login forbidden |
| Firewall | only port 4242 open |
| Users & groups | admin user in `sudo` group, strict hostname rules |
| Sudo policy | limited auth retries, custom error message, full command logging, TTY mode enforced |
| Password policy | 30-day expiry, 2-day minimum, warning at 7 days, length ≥ 10 with complexity checks — including root |
| Monitoring | `monitoring.sh` broadcasts system stats (CPU, RAM, disk, LVM use, TCP connections, sudo count…) with `wall` every 10 minutes via cron |
