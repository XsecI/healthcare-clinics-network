# Healthcare Clinics Network 🏥

**A Cisco Packet Tracer project connecting three healthcare clinics to a central set of network services.**

مشروع شبكات متكامل يربط ثلاث عيادات صحية ببعضها وبخادم مركزي، مع تقسيم الشبكة إلى شبكات فرعية، وعنونة ديناميكية (DHCP)، وتوجيه (RIP v2)، وخدمات ويب وبريد وDNS، ودمج لأجهزة إنترنت الأشياء (IoT).

**Author:** عبدالله صالح إبراهيم الزبيدي

---

## 📌 Overview

The project designs and simulates an integrated network for three clinics:

| Clinic | Subnet | Router |
|---|---|---|
| Al-Qouz Clinic | `192.168.1.x` | Al-Qouz Router |
| Al-Qunfudah Clinic | `192.168.2.x` | Al-Qunfudah Router |
| Al-Muzailif Clinic | `192.168.3.x` | Al-Muzailif Router |

Each clinic has its own subnet, switch, end devices, and an access point for wireless IoT devices. All routers are interconnected and exchange routes using **RIP v2**.

---

## 🧩 Network Components

- **Routers** — inter-clinic routing, DHCP server for each subnet, RIP v2
- **Switches** — wired LAN connectivity inside each clinic
- **PCs** — clinic staff workstations
- **Servers** — Web (HIS), Email, DNS
- **Access Points** — wireless connectivity for IoT devices
- **IoT devices** — smart air conditioners, smoke detectors, alarm sirens, thermostats

---

## ⚙️ Implemented Services

| Service | Description |
|---|---|
| **DHCP** | Routers assign IP address, subnet mask, default gateway, and DNS server automatically to each device |
| **RIP v2** | Dynamic routing between the three clinic routers |
| **Web** | Central web server hosting the Healthcare Information System (HIS); accessible from a browser in every clinic |
| **Email** | Internal mail server with accounts for the clinics; sending/receiving between branches tested |
| **DNS** | Maps a domain name to the web server IP (`www.hospital.com`); DNS server delivered via DHCP |
| **IoT** | Smart devices connected wirelessly to access points and linked to the central server |

### Key addresses

| Item | Address |
|---|---|
| Web server IP | `192.168.2.4` |
| Web server gateway | `192.168.2.1` |
| Web domain | `www.hospital.com` |

---

## ✅ Testing

- **ICMP (ping)** between devices and across clinics
- **PDU simulation** in Packet Tracer to verify end-to-end delivery
- Email sending and receiving between clinics
- Web page access through the DNS domain name

---

## 📂 Repository Structure

```
.
├── report/Report-AR.pdf                      # Full project report (Arabic)
├── simulation/Healthcare-Clinics-Network.pkt # Cisco Packet Tracer file
└── README.md
```

## ▶️ How to Run

1. Install **Cisco Packet Tracer** (version compatible with the `.pkt` file).
2. Open `simulation/Healthcare-Clinics-Network.pkt`.
3. Wait for the network to converge (routing and DHCP).
4. Test with `ping` between PCs in different clinics, or open the web browser on any PC and enter `www.hospital.com`.

---

## 📖 Project Report

- [Full report (Arabic)](report/Report-AR.pdf)
