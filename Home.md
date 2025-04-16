


# SFTP Cluster Infrastructure Runbook

This document describes how to deploy and operate a 3-node SFTP server cluster using Vagrant, with scheduled file exchange between servers and log analysis capabilities.

## Infrastructure Overview

The setup consists of:
- 3 Ubuntu virtual machines running SFTP servers
- SSH key-based authentication between servers
- Scheduled file exchange every 5 minutes
- Security auditing with rkhunter
- Log analysis tool for generating reports

## Prerequisites

- [[VirtualBox](https://www.virtualbox.org/wiki/Downloads)](https://www.virtualbox.org/wiki/Downloads)
- [[Vagrant](https://www.vagrantup.com/downloads)](https://www.vagrantup.com/downloads)
- SSH key pair for SFTP authentication

## Deployment Guide

### Step 1: Prepare the Environment

1. Create a new directory for your project
```bash
mkdir sftp-cluster && cd sftp-cluster
```

2. Generate SSH key for SFTP authentication:
```bash
ssh-keygen -t rsa -b 4096 -f my_sftp_key -N ""
```

3. Create the Vagrantfile in the project directory (this file is already provided in your setup)

4. Create the bash script for inter-server file exchange:
```bash
# Create script.sh file with the provided bash script content
```

### Step 2: Deploy the Infrastructure

1. Start the virtual machines:
```bash
vagrant up
```

2. Verify the deployment:
```bash
vagrant status
```

Expected output:
```
Current machine states:

sftp1                     running (virtualbox)
sftp2                     running (virtualbox)
sftp3                     running (virtualbox)
```

### Step 3: SSH Access to VMs

Access any of the VMs using:
```bash
vagrant ssh sftp1
# or
vagrant ssh sftp2
# or
vagrant ssh sftp3
```

### Step 4: Understanding the Setup

#### Network Configuration
- sftp1: 192.168.10.11
- sftp2: 192.168.10.12
- sftp3: 192.168.10.13

#### User Accounts
- A user named `sftpuser` is created on each machine
- SSH key authentication is configured for this user

#### Scheduled Tasks
- Each server runs a script every 5 minutes that creates files on the other two servers
- The files contain timestamps and server identification

#### Security
- rkhunter security auditing tool is installed and configured
- Security checks are performed and logged to `/vagrant/[hostname]-check.log`

## Log Analysis

### Python Log Parser

The Python script analyzes the SFTP server logs to generate reports on file creation activity between servers.

#### Running the Log Parser

1. Place the log files in the `logs` directory
2. Run the parser:
```bash
python3 log_parser.py
```

3. The script generates a report showing:
   - Which machine created how many files
   - Source and destination IP addresses
   - Time summary of activities

## Maintenance Tasks

### Checking Security Logs

Review the security audit logs:
```bash
cat /vagrant/sftp1-check.log
```

### Manual Execution of File Creation

You can manually run the file creation script:
```bash
vagrant ssh sftp1 -c "sudo -u sftpuser /home/sftpuser/script.sh"
```

### Verifying SFTP Connectivity

Test SFTP connectivity between servers:
```bash
vagrant ssh sftp1 -c "sftp -i /home/sftpuser/.ssh/id_rsa sftpuser@192.168.10.12"
```

## Troubleshooting

### SSH Connection Issues

If you encounter SSH connection problems:
- Verify SSH service is running: `systemctl status sshd`
- Check SSH key permissions: `ls -la /home/sftpuser/.ssh/`
- Review SSH logs: `tail -f /var/log/auth.log`

### Cron Job Issues

If scheduled tasks aren't running:
- Check crontab: `sudo crontab -u sftpuser -l`
- Verify script permissions: `ls -la /home/sftpuser/script.sh`
- Check for errors in syslog: `tail -f /var/log/syslog | grep CRON`

### Log Parser Issues

If the log parser is not working:
- Verify log files are in the correct location
- Check Python dependencies are installed
- Run with verbose output for debugging: `python3 log_parser.py --verbose`

## Shutdown Procedure

To shut down the infrastructure:
```bash
vagrant halt
```

To completely remove the virtual machines:
```bash
vagrant destroy -f
```