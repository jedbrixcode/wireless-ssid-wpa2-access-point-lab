# IP Addressing Table

## LAN Network

| Parameter | Value |
|---|---|
| Network | `192.168.50.0/24` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.50.1` |
| DHCP pool | `WLAN` |
| Excluded range | `192.168.50.1`–`192.168.50.20` |
| DHCP client range after exclusion | `192.168.50.21`–`192.168.50.254` |

## Device Address Inventory

| Device | Connection | IPv4 Address | Subnet Mask | Default Gateway | Assignment |
|---|---|---|---|---|---|
| R1 `GigabitEthernet0/0` | SW1 `GigabitEthernet0/1` | `192.168.50.1` | `255.255.255.0` | — | Static |
| Server0 | SW1 `FastEthernet0/1` | `192.168.50.10` | `255.255.255.0` | `192.168.50.1` | Static per lab plan |
| Laptop0 | AP1 / `LabWiFi` | `192.168.50.21` | `255.255.255.0` | `192.168.50.1` | DHCP, verified |
| Smartphone0 | AP1 / `LabWiFi` | `192.168.50.22` | `255.255.255.0` | `192.168.50.1` | DHCP, verified |
| PC0 | AP2 / `LabWiFi-Guest` | `192.168.50.24` | `255.255.255.0` | `192.168.50.1` | DHCP, verified |

The three wireless client addresses are visible in the supplied client `ipconfig` screenshot and in R1's DHCP binding output. Laptop0 and Smartphone0 connect through AP1 (Main House), while PC0 connects through AP2 (Remote Garage).

Both access points provide connectivity to the same LAN and use R1 (`192.168.50.1`) as the default gateway.

## DHCP Lease Evidence

The captured `show ip dhcp binding` output lists:

| DHCP Address | Client |
|---|---|
| `192.168.50.21` | Laptop0 |
| `192.168.50.22` | Smartphone0 |
| `192.168.50.24` | PC0 |

The DHCP pool output reports three leased addresses and one excluded-address entry/range. The gap at `.23` is not assigned to a client in the supplied evidence.

## Wireless Access Point Inventory

| Access Point | Deployment Area | SSID | Channel | Security |
|---|---|---|---:|---|
| AP1 | Main House | `LabWiFi` | 6 | WPA2-PSK / AES |
| AP2 | Remote Garage | `LabWiFi-Guest` | 11 | WPA2-PSK / AES |

Both access points connect to SW1 through Ethernet and provide wireless access to the same `192.168.50.0/24` network.

The different SSIDs identify the wireless coverage areas but do not create separate IP networks.