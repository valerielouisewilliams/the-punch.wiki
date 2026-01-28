# Logging Into the EC2 Backend Server
This project’s backend is hosted on an AWS EC2 instance (Amazon Linux).
Access is done via SSH using a .pem key file.

## Prerequisites
* An AWS EC2 key pair file (e.g. punch-ec2-key.pem)
* The key file downloaded locally
* SSH installed on your machine
* The EC2 instance is running
* Port 22 (SSH) is allowed in the EC2 security group

## Steps
### 1. Locate the EC2 Public IP Address
In the AWS Console:
Go to EC2 → Instances
Select the backend instance
Copy the Public IPv4 address
(If the instance does not have an Elastic IP attached, this address may change when the instance is stopped and started.)

### 2. Prepare the SSH Key (One-Time Setup)
Ensure the key file has the correct permissions:
chmod 400 path/to/punch-ec2-key.pem
SSH will fail if the key permissions are too open.

### 3. SSH Into the Instance
From your terminal, run:
ssh -i path/to/punch-ec2-key.pem ec2-user@<PUBLIC_IP>
Example:
ssh -i ~/Downloads/punch-ec2-key.pem ec2-user@3.130.171.129
Notes:
The username for Amazon Linux is always ec2-user
If prompted to trust the host, type yes

### 4. Successful Login
You are successfully logged in when you see a prompt like:
[ec2-user@ip-172-31-xx-xxx ~]$

## Common Issues & Fixes
SSH hangs or times out
This usually means your current network blocks outbound SSH (port 22).
Common causes:
Campus Wi-Fi
Public Wi-Fi
Corporate networks
Fixes:
Switch to a home network
Use a phone hotspot
Use EC2 Instance Connect (browser-based SSH from the AWS Console)
Permission denied (publickey)
Possible causes:
Wrong .pem file
Incorrect file permissions (re-run chmod 400)
Wrong username (must be ec2-user)
SSH worked before but not now
The EC2 public IP may have changed.
Check the current Public IPv4 address in the EC2 console and retry.
Using an Elastic IP prevents this issue.
Optional: SSH Config Shortcut
To simplify future logins, add the following to ~/.ssh/config:
Host punch-ec2
  HostName <PUBLIC_IP>
  User ec2-user
  IdentityFile ~/Downloads/punch-ec2-key.pem
Then connect with:
ssh punch-ec2

## Notes
Never commit .pem files to GitHub
Restrict SSH access to trusted IPs in production
EC2 browser-based SSH is a reliable fallback on restricted networks