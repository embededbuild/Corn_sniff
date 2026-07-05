# 🌽 CORNTENNA v2

[ LOCAL NETWORK RECON TERMINAL ]

*"The network talks. We just listen — and now, we don't even show up as ourselves."*

Built on an ESP32 because laptops are expensive and curiosity is free.

---

## What is CORNTENNA?

CORNTENNA is a handheld network reconnaissance tool designed to map the digital neighborhood around you.

Plug it in.

Connect to a network.

Watch the devices reveal themselves.

Routers.
Phones.
Printers.
Smart TVs.
Mystery boxes with suspiciously open ports.

Every device leaves a trail.

CORNTENNA follows it.

**v2 adds a twist: CORNTENNA no longer walks in wearing its real name tag.**

---

## What's New in v2

### 🎭 MAC Address Randomization

On every boot, CORNTENNA now generates a fresh, random, locally-administered MAC address and spoofs it onto the Wi-Fi station interface *before* it ever scans or joins a network.

- Random MAC generated from hardware entropy (`esp_random`)
- Locally-administered bit forced on, multicast bit forced off — so it looks like a normal (if anonymous) device, not garbage traffic
- Applied automatically at startup, no command needed
- New MAC printed to serial so you know who you're pretending to be

Translation: every session, CORNTENNA shows up to the network as a stranger. No persistent hardware fingerprint tying scans back to your device over time.

```
>> Generate random Mac: 02:4F:A1:9B:2C:E7
New MAC: 02:4F:A1:9B:2C:E7
```

Everything else — device discovery, port scanning, fingerprinting, the terminal itself — works exactly like v1. This release is about *how CORNTENNA shows up*, not what it does once it's there.

---

## Features

### 🎭 Identity Spoofing

- Randomized MAC on every boot
- Locally-administered, non-multicast address generation
- No persistent hardware identity across sessions

### 📡 Wireless Recon

- Scan nearby Wi-Fi networks
- View signal strength
- Identify security types
- Interactive network selection

### 👁 Device Discovery

- ARP-assisted device detection
- Local subnet enumeration
- MAC address collection
- Live device inventory

### 🔍 Port Recon

Scans common services including:

```
21   FTP
22   SSH
23   Telnet
80   HTTP
443  HTTPS
445  SMB
554  RTSP
8080 HTTP-Alt
8443 HTTPS-Alt
9100 Printer
```

### 🧬 Device Fingerprinting

Recognizes hardware vendors including:

- Apple
- Samsung
- Cisco
- Google
- Amazon
- Ubiquiti
- Netgear
- TP-Link
- Raspberry Pi
- Espressif
- Sony
- Microsoft
- Synology

### ⚡ Connection Intelligence

- RSSI monitoring
- Signal quality grading
- Gateway information
- Local IP information
- Subnet details

---

## Terminal Commands

```
WIFI         Scan and connect
STATUS       Display connection info
SCAN         Discover devices
LIST         Show device inventory
DISCONNECT   Drop Wi-Fi connection
CLEAR        Clear discovered devices
PING         Test console response
```

MAC randomization is automatic — it happens at boot, no command required.

---

## Example Session

```
===================================================
                    CORNTENNA
===================================================

>> Generate random Mac: 02:4F:A1:9B:2C:E7
New MAC: 02:4F:A1:9B:2C:E7

>> Scanning for networks....

[1] CoffeeShop_WiFi
[2] Home_Network
[3] Definitely_Not_FBI_Van

>> 2

>> Connected!

IP Address : 192.0.2.101

>> SCAN

>> Running TCP discovery...

>> Device: 192.0.2.10
>> Open ports: 80,443

>> Device: 198.51.100.22
>> Open ports: 22,80

>> Device: 203.0.113.7
>> Open ports: 9100

>> TCP discovery done

>> LIST

  +===================+==================+=============================+===========+==========+
  || MAC              || IP              || OPEN PORTS                || Device    || Source  |
  +===================+==================+=============================+===========+==========+
  || B8:3E:59:XX:XX:X || 192.0.2.10      || 80,443                    || Apple     || TCP     |
  || DC:A6:32:XX:XX:X || 198.51.100.22   || 22,80                     || Raspberry || TCP     |
  || A0:B3:CC:XX:XX:X || 203.0.113.7     || 9100                      || Printer   || TCP     |
  +===================+==================+=============================+===========+==========+
   Total: 3
```

---

## Hardware

```
ESP32 Development Board
USB Cable
Serial Terminal
Questionable Sleep Schedule
```

---

## Build

### Requirements

- Arduino IDE
- ESP32 Board Package

### Libraries

```
WiFi.h
esp_wifi.h
esp_random.h
WiFiUdp.h
lwip/etharp.h
lwip/netif.h
lwip/tcpip.h
```

Open in Arduino IDE.

```
Board: ESP32 Dev Module
Baud: 115200
```

Compile.

Upload.

Observe.

---

## Roadmap Notes

MAC spoofing currently applies to Station (STA) mode only. AP mode spoofing is scaffolded in but commented out — flip it on if you're running CORNTENNA as an access point too.

---

## Philosophy

Networks are ecosystems.

Every device broadcasts a story.

Most people never notice.

CORNTENNA exists for the people who do.

Not because we want to break things.

Because we want to understand them.

And now, we'd rather do it without leaving our name on the guestbook.

---

## Legal

Only scan networks you own or have permission to analyze.

MAC randomization is for privacy and anonymity during authorized testing — not for evading detection on networks you don't have permission to be on.

Don't be the reason your ISP sends weird emails.

---

### WE ARE ALL JUST DEVICES ON SOMEBODY ELSE'S NETWORK. NONE OF US ARE WHO WE SAY WE ARE.

🌽
