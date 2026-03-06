# 🦈 Wireshark Network Analysis Lab

![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?&style=for-the-badge)

## 📌 Objective

This lab documents my hands-on experience using Wireshark to capture and analyse network traffic, with a focus on **detecting suspicious and malicious activity**. The goal is to develop practical packet analysis skills relevant to network security monitoring and SOC operations.

---

## 🧪 Lab Environment

| Component        | Details                        |
|------------------|-------------------------------|
| Tool             | Wireshark                      |
| OS               | Windows / Linux                |
| Network Setup    | Local lab / controlled environment |
| Capture Files    | `.pcap` files included in `/captures` folder |

---

## 🔍 Analysis Performed

### 1. Detecting Suspicious Traffic
- Identifying unusual port activity and unexpected outbound connections
- Spotting potential port scanning behaviour
- Detecting unencrypted credential transmission

### 2. Malicious Traffic Indicators
- Identifying malformed packets and protocol anomalies
- Recognising patterns associated with network reconnaissance
- Flagging repeated failed connection attempts

### 3. Traffic Filtering Techniques
Key Wireshark display filters used throughout this lab:

```wireshark
# Filter by IP address
ip.addr == 192.168.1.1

# Filter suspicious HTTP POST requests (potential credential theft)
http.request.method == "POST"

# Filter DNS queries (detecting unusual lookups)
dns

# Filter TCP SYN packets (detect port scanning)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Filter ARP traffic (detect ARP spoofing)
arp

# Filter by port
tcp.port == 4444
```

---

## 📂 Repository Structure

```
Wireshark-Network-Analysis-Lab/
│
├── README.md
├── captures/
│   └── (your .pcap files go here)
├── analysis/
│   └── findings.md        ← document what you found in each capture
└── screenshots/
    └── (Wireshark screenshots of key findings)
```

---

## 📋 Key Findings

> *(Update this section as you document each .pcap file)*

| Capture File       | Traffic Type        | Finding / Observation              |
|--------------------|---------------------|------------------------------------|
| capture_01.pcap    | TCP                 | Detected repeated SYN packets — potential port scan |
| capture_02.pcap    | HTTP                | Plaintext credentials observed in POST request |
| *(add more)*       |                     |                                    |

---

## 📸 Screenshots

> *(Add Wireshark screenshots to the `/screenshots` folder and reference them here)*

---

## 🧠 Skills Demonstrated

- Network packet capture and analysis
- Identifying Indicators of Compromise (IoCs) in network traffic
- Writing and applying Wireshark display filters
- Documenting security findings in a structured format

---

## 📚 References

- [Wireshark Official Documentation](https://www.wireshark.org/docs/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

---

*Part of my cybersecurity portfolio — Gabriel Johannes | NUST Honours in Communication Networks*
