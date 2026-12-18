# Linux Networking and System Monitoring (Kali Linux)

> **Note:** Only use scanning, sniffing, spoofing and wireless tools on your own lab or on systems you have written permission to test.

## Table of Contents
1. [Networking Commands](#part-1-networking-commands-in-kali-linux)
2. [System Monitoring](#part-2-linux-system-monitoring)

---

# Part 1: Networking Commands in Kali Linux

## Index of Commands Covered

### Interface and IP Configuration
- `ip a`, `ip link`, `ip addr` – View and manage interfaces and IPs
- `ifconfig`, `iwconfig` – Legacy interface tools
- `nmcli` – NetworkManager CLI
- `hostnamectl` – View or set hostname

### MAC Address
- `macchanger` – View or spoof MAC address
- `ethtool` – NIC details

### Connectivity Testing
- `ping`, `traceroute`, `tracepath`, `mtr`, `hping3`, `fping`

### Routing and ARP
- `ip route`, `route`, `ip neigh`, `arp`, `arping`

### DNS
- `nslookup`, `dig`, `host`, `whois`, `dnsenum`, `dnsrecon`, `fierce`

### Ports and Sockets
- `ss`, `netstat`, `lsof`

### Network Scanning
- `nmap`, `masscan`, `rustscan`, `netdiscover`, `arp-scan`

### Netcat and Socat
- `nc`, `ncat`, `socat`

### Packet Capture
- `tcpdump`, `tshark`, `wireshark`

### Firewall
- `iptables`, `nft`, `ufw`

### Wireless
- `iw`, `rfkill`, `airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng`, `wifite`

### Remote Access and Tunneling
- `ssh`, `scp`, `sftp`, `proxychains4`, `chisel`, `sshuttle`, `telnet`

### File Transfer
- `wget`, `curl`, `python3 -m http.server`, `rsync`, `ftp`, `smbclient`

### Network Services
- `systemctl`, `service`

### Traffic Manipulation (MITM)
- `ettercap`, `bettercap`, `arpspoof`, `responder`

### Bandwidth Monitoring
- `iftop`, `nload`, `vnstat`, `iptraf-ng`, `nethogs`

### Service Enumeration
- `enum4linux`, `smbmap`, `snmpwalk`, `onesixtyone`, `showmount`, `rpcclient`, `ldapsearch`

---

## 1. Interface and IP Configuration

```bash
ip a                                  # Show all interfaces and IP addresses
ip link show                          # Show link status
ip link set eth0 up                   # Enable interface
ip link set eth0 down                 # Disable interface
ip addr add 192.168.1.50/24 dev eth0  # Assign an IP
ip addr del 192.168.1.50/24 dev eth0  # Remove an IP
ifconfig                              # Legacy, use ip a instead
iwconfig                              # Wireless interface info (legacy)
hostname                              # Show hostname
hostnamectl set-hostname kali-lab     # Set hostname
```

### NetworkManager (nmcli)
```bash
nmcli device status                                  # Interface status
nmcli connection show                                # Saved connections
nmcli device wifi list                               # Scan Wi-Fi networks
nmcli device wifi connect <SSID> password <pass>     # Connect to Wi-Fi
nmcli connection up <name>                           # Bring a connection up
nmcli connection down <name>                         # Bring a connection down
```

## 2. MAC Address and NIC Details

```bash
macchanger -s eth0                    # Show current MAC
ip link set eth0 down                 # Interface must be down to change MAC
macchanger -r eth0                    # Random MAC
macchanger -m 00:11:22:33:44:55 eth0  # Set a specific MAC
macchanger -p eth0                    # Restore permanent MAC
ip link set eth0 up
ethtool eth0                          # Speed, duplex, link status
```

## 3. Connectivity Testing

```bash
ping -c 4 google.com                  # Send 4 ICMP packets
ping6 <ipv6-address>                  # IPv6 ping
traceroute google.com                 # Show path to host
tracepath google.com                  # Traceroute without root
mtr google.com                        # Live traceroute + ping
fping -a -g 192.168.1.0/24            # Ping sweep, show alive hosts
hping3 -S -p 80 <target>              # Send custom TCP SYN packets
hping3 -1 <target>                    # ICMP mode
```

## 4. Routing and ARP

```bash
ip route                              # Show routing table
ip route add default via 192.168.1.1  # Add default gateway
ip route del default                  # Remove default gateway
route -n                              # Legacy routing table
ip neigh                              # ARP / neighbor table
arp -a                                # ARP cache (legacy)
arping -I eth0 192.168.1.1            # ARP ping
```

## 5. DNS Commands

```bash
nslookup google.com                   # Basic DNS lookup
dig google.com                        # Detailed DNS query
dig google.com MX                     # Mail servers
dig google.com NS                     # Name servers
dig google.com TXT                    # TXT records
dig google.com ANY                    # All records
dig @8.8.8.8 google.com               # Use a specific DNS server
dig -x 8.8.8.8                        # Reverse lookup
dig axfr domain.com @ns1.domain.com   # Zone transfer (only on your own lab)
host google.com                       # Simple lookup
whois google.com                      # Domain registration info
dnsenum domain.com                    # DNS enumeration
dnsrecon -d domain.com                # DNS recon
fierce --domain domain.com            # Subdomain discovery
cat /etc/resolv.conf                  # DNS servers in use
cat /etc/hosts                        # Local hostname mappings
```

## 6. Ports, Sockets and Connections

```bash
ss -tulnp                             # Listening TCP/UDP ports + process
ss -s                                 # Socket summary
ss -tn state established              # Established TCP connections
netstat -tulnp                        # Legacy equivalent
lsof -i                               # All network-using processes
lsof -i :80                           # Who is using port 80
```

## 7. Network Scanning

### Nmap
```bash
nmap 192.168.1.1                      # Basic scan
nmap -sn 192.168.1.0/24               # Host discovery (no port scan)
nmap -p- <target>                     # All 65535 ports
nmap -p 22,80,443 <target>            # Specific ports
nmap -sS <target>                     # SYN (stealth) scan
nmap -sT <target>                     # TCP connect scan
nmap -sU <target>                     # UDP scan
nmap -sV <target>                     # Service version detection
nmap -O <target>                      # OS detection
nmap -sC <target>                     # Default scripts
nmap -A <target>                      # Aggressive (OS, version, scripts, traceroute)
nmap --script vuln <target>           # Vulnerability scripts
nmap -T4 -Pn <target>                 # Faster timing, skip host discovery
nmap -oN scan.txt <target>            # Save normal output
nmap -oX scan.xml <target>            # Save XML output
nmap -oA scan <target>                # Save all formats
```

### Other Scanners
```bash
masscan -p1-65535 <target> --rate=1000   # Very fast port scanner
rustscan -a <target>                     # Fast scanner, pipes into nmap
netdiscover -r 192.168.1.0/24            # ARP-based host discovery
arp-scan -l                              # Scan local network
```

## 8. Netcat and Socat

```bash
nc -zv <target> 1-1000                # Port scan
nc <target> 80                        # Connect / banner grab
nc -lvnp 4444                         # Start a listener
nc -lvnp 9999 > received_file         # Receive a file
nc <target> 9999 < file               # Send a file
ncat --ssl <target> 443               # SSL connection
socat TCP-LISTEN:8080,fork TCP:<target>:80   # Port forward / relay
```

## 9. Packet Capture and Analysis

```bash
tcpdump -i eth0                       # Capture on interface
tcpdump -i eth0 port 80               # Filter by port
tcpdump -i eth0 host 192.168.1.10     # Filter by host
tcpdump -i eth0 -nn                   # Do not resolve names or ports
tcpdump -i eth0 -w capture.pcap       # Save to file
tcpdump -r capture.pcap               # Read a capture
tshark -i eth0                        # Terminal Wireshark
tshark -r capture.pcap -Y "http"      # Apply a display filter
wireshark &                           # GUI
```

## 10. Firewall

### iptables
```bash
iptables -L -n -v                                  # List rules
iptables -A INPUT -p tcp --dport 22 -j ACCEPT      # Allow SSH
iptables -A INPUT -s 192.168.1.100 -j DROP         # Block an IP
iptables -D INPUT 1                                # Delete rule number 1
iptables -F                                        # Flush all rules
```

### nftables
```bash
nft list ruleset                      # Show all rules
```

### ufw
```bash
ufw status                            # Firewall status
ufw enable                            # Enable firewall
ufw allow 22/tcp                      # Allow SSH
ufw deny 80                           # Block port 80
ufw delete allow 22/tcp               # Remove a rule
```

## 11. Wireless Networking

```bash
iwconfig                              # Wireless interface info
iw dev                                # List wireless devices
iw dev wlan0 scan                     # Scan for networks
rfkill list                           # Check blocked devices
rfkill unblock wifi                   # Unblock Wi-Fi
airmon-ng                             # List wireless interfaces
airmon-ng check kill                  # Kill interfering processes
airmon-ng start wlan0                 # Enable monitor mode
airodump-ng wlan0mon                  # Scan nearby networks
airodump-ng -c <ch> --bssid <BSSID> -w out wlan0mon   # Capture on one AP
aireplay-ng --deauth 10 -a <BSSID> wlan0mon           # Deauth test
aircrack-ng -w wordlist.txt out-01.cap                # Crack handshake
wifite                                # Automated wireless auditing
airmon-ng stop wlan0mon               # Back to managed mode
```

## 12. Remote Access and Tunneling

```bash
ssh user@host                         # Connect via SSH
ssh -p 2222 user@host                 # Custom port
ssh -L 8080:localhost:80 user@host    # Local port forward
ssh -R 9090:localhost:80 user@host    # Remote port forward
ssh -D 1080 user@host                 # Dynamic SOCKS proxy
ssh-keygen                            # Generate SSH key pair
ssh-copy-id user@host                 # Copy key to server
scp file user@host:/path              # Secure copy
sftp user@host                        # Secure FTP
proxychains4 nmap -sT <target>        # Route a tool through a proxy
sshuttle -r user@host 10.0.0.0/24     # VPN-like tunnel over SSH
chisel server -p 8000 --reverse       # Chisel tunneling server
telnet <host> <port>                  # Raw TCP connection test
```

## 13. File Transfer Over the Network

```bash
wget http://site/file                 # Download a file
curl -O http://site/file              # Download a file
curl https://example.com              # Fetch page content
curl -I http://site                   # Headers only
curl -X POST -d "a=b" http://site     # POST request
python3 -m http.server 8000           # Quick web server in current dir
rsync -avz src user@host:dest         # Sync files over SSH
ftp <host>                            # FTP client
smbclient //host/share                # SMB share client
```

## 14. Network Services (Start/Stop)

```bash
systemctl start ssh                   # Start SSH
systemctl stop ssh                    # Stop SSH
systemctl status ssh                  # Check status
systemctl enable ssh                  # Start on boot
systemctl start apache2               # Start web server
systemctl restart NetworkManager      # Restart networking
service networking restart            # Legacy restart
```

## 15. Traffic Manipulation / MITM (Lab Only)

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward   # Enable IP forwarding
arpspoof -i eth0 -t <victim> <gateway>   # ARP spoofing
ettercap -G                              # GUI MITM tool
bettercap -iface eth0                    # Modern MITM framework
responder -I eth0                        # LLMNR/NBT-NS poisoning
```

## 16. Bandwidth and Traffic Monitoring

```bash
iftop                                 # Live bandwidth per connection
nload                                 # Live in/out graph
vnstat                                # Traffic stats over time
iptraf-ng                             # Interactive network monitor
nethogs                               # Bandwidth per process
```

## 17. Service Enumeration

```bash
enum4linux -a <target>                # SMB / Windows enumeration
smbmap -H <target>                    # List SMB shares and permissions
snmpwalk -v2c -c public <target>      # Walk SNMP data
onesixtyone <target>                  # SNMP community string check
showmount -e <target>                 # NFS exports
rpcclient -U "" <target>              # RPC null session
ldapsearch -x -H ldap://<target>      # LDAP query
```

---

# Part 2: Linux System Monitoring

## Introduction to System Monitoring
Monitoring system resources is essential to ensure optimal performance, detect issues, and troubleshoot problems in Linux. Various tools allow us to monitor CPU, memory, disk usage, network activity, and running processes.

## Index of Commands Covered

### CPU and Memory Monitoring
- `top` – Real-time system monitoring
- `htop` – Interactive process viewer (requires installation)
- `vmstat` – Report system performance statistics
- `free -m` – Show memory usage

### Disk Monitoring
- `df -h` – Check disk space usage
- `du -sh /path` – Show disk usage of a specific directory
- `iostat` – Display CPU and disk I/O statistics

### Network Monitoring
- `ip a` – Show network interface details
- `ifconfig` – Show network interfaces (deprecated, use `ip a`)
- `netstat -tulnp` – Show active connections and listening ports
- `ss -tulnp` – Alternative to `netstat` for socket statistics
- `ping hostname` – Test network connectivity
- `traceroute hostname` – Show network path to a host
- `nslookup domain` – Get DNS resolution details
- `iftop`, `nload`, `nethogs` – Live bandwidth monitoring

### Log Monitoring
- `tail -f /var/log/syslog` – Live monitoring of system logs
- `journalctl -f` – Live system logs for systemd-based distros
- `dmesg | tail` – View kernel logs

## CPU and Memory Monitoring

### Using `top`
To view real-time CPU and memory usage:
```bash
top
```
Press `q` to quit.

### Using `htop`
A user-friendly alternative:
```bash
sudo apt install htop
htop
```
Use arrow keys to navigate and `F9` to kill processes.

### Using `vmstat`
To check CPU, memory, and I/O stats:
```bash
vmstat 1 5  # Update every 1 sec, show 5 updates
```

### Checking Memory Usage
```bash
free -m
```
Shows free and used memory in megabytes.

## Disk Monitoring

### Using `df`
Check available disk space:
```bash
df -h
```

### Using `du`
Find the size of a directory:
```bash
du -sh /var/log
```

### Using `iostat`
Check disk and CPU usage:
```bash
sudo apt install sysstat   # if iostat is missing
iostat
```

## Network Monitoring

### Checking Network Interfaces
```bash
ip a  # Show IP addresses and interfaces
```

### Viewing Open Ports and Connections
```bash
netstat -tulnp  # Show listening ports
ss -tulnp       # Alternative to netstat
```

### Testing Connectivity
```bash
ping google.com        # Test internet connection
traceroute google.com  # Trace the path to Google
```

### Checking DNS Resolution
```bash
nslookup example.com
```

### Live Bandwidth Monitoring
```bash
sudo iftop      # Bandwidth per connection
sudo nethogs    # Bandwidth per process
nload           # In/out traffic graph
```

## Log Monitoring

### Live Monitoring of System Logs
```bash
tail -f /var/log/syslog  # Follow logs in real-time
journalctl -f            # Systemd logs
```

### Checking Kernel Logs
```bash
dmesg | tail
```
