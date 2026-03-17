# Architecture

## Hosts

### soc01
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- IP: 192.168.110.161

### web01
- Apache victim server
- Wazuh Agent
- SOC NIC: 192.168.110.100
- External NIC: 192.168.220.113

### kali
- Attacker
- Phishing server
- IP: 192.168.220.110

---

## Network Segmentation

192.168.110.0/24 → SOC / Management  
192.168.220.0/24 → External / Attacker  

web01 is dual-homed (two NICs) on SOC and external networks.
