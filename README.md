# Network Task

## Environment Used

* WSL (Ubuntu 24.04)
* Shell Commands

---

## Step 1: Create Project Directory

```bash
mkdir network-task
cd network-task
```

Purpose:
Created a working directory for the network task.

---

## Step 2: Update Package Repository

```bash
sudo apt update
```

Purpose:
Updates package information from Ubuntu repositories.

---

## Step 3: Install DNS Utilities

```bash
sudo apt install bind9-dnsutils -y
```

Purpose:
Installs nslookup utility.

---

## Step 4: Find IP Address of Domain

```bash
nslookup guvi.in
```

Purpose:
Retrieves the IP address associated with the domain guvi.in.

---

## Step 5: Check CPU Usage

```bash
top
```

Purpose:
Displays real-time CPU and process utilization.

Exit:

```bash
q
```

---

## Step 6: Check Memory Usage

```bash
free -h
```

Purpose:
Displays memory and swap usage in human-readable format.

---

## Step 7: Test Connectivity Between Two Nodes

```bash
ping google.com
```

Purpose:
Checks network connectivity between the local machine and a remote host.

Stop:

```bash
Ctrl + C
```

---

## Step 8: Install Net Tools

```bash
sudo apt install net-tools -y
```

Purpose:
Installs networking tools including netstat.

---

## Step 9: Check Whether Port 9000 Is Listening

```bash
sudo netstat -tulnp | grep 9000
```

Purpose:
Checks whether any service is listening on port 9000.

---

## Step 10: Verify Port Using SS Command

```bash
sudo ss -tulnp | grep 9000
```

Purpose:
Displays listening ports and active socket connections.

---

## Step 11: Check Application Accessibility

```bash
curl -I --max-time 10 http://guvi.com:9000
```

Purpose:
Tests whether the application is reachable through port 9000.

---

## Step 12: Install Netcat

```bash
sudo apt install netcat-openbsd -y
```

Purpose:
Installs netcat utility for network connectivity testing.

---

## Step 13: Verify Port Connectivity

```bash
nc -zvw5 guvi.com 9000
```

Purpose:
Checks whether port 9000 is reachable from the client side.

---

## Step 14: Install Firewall Utility

```bash
sudo apt install ufw -y
```

Purpose:
Installs Uncomplicated Firewall (UFW).

---

## Step 15: Check Firewall Status

```bash
sudo ufw status
```

Purpose:
Displays current firewall status and rules.

---

## Step 16: Install System Monitoring Tools

```bash
sudo apt install sysstat -y
```

Purpose:
Installs advanced monitoring utilities.

---

## Step 17: Check Detailed CPU Statistics

```bash
mpstat
```

Purpose:
Displays processor utilization statistics.

---

## Step 18: Check System and Memory Statistics

```bash
vmstat 1
```

Purpose:
Displays virtual memory, process, and CPU statistics.

Stop:

```bash
Ctrl + C
```

---

# Conclusion

The IP address of the domain was successfully identified using nslookup. CPU and memory utilization were monitored using top, free -h, mpstat, and vmstat commands. Network connectivity was verified using ping. Port 9000 accessibility was checked using netstat, ss, curl, and netcat commands.

The connection attempts to guvi.com:9000 timed out, indicating that port 9000 is not accessible from the client side. The port may be closed, blocked by firewall/security rules, or the application may not be listening on port 9000.
