# Dual Access Point Wireless LAN Coverage Lab

A Cisco Packet Tracer project demonstrating wireless LAN configuration, WPA2-PSK security, multiple access points, router-based DHCP addressing, and wireless client connectivity.

## Project Overview

This lab simulates a wireless LAN with two access points deployed in different physical areas of a property, such as a main house and a remote garage.

Both access points connect through Ethernet to a central Cisco 2960 switch, allowing wireless clients in either coverage area to access the same LAN and communicate through the main Cisco 2911 router.

The project demonstrates how a wired Ethernet backhaul can extend wireless coverage to a physically separated area without requiring a second router or a separate IP subnet.

The network consists of:

- **R1** — Cisco 2911 router providing the LAN default gateway and DHCP service.
- **SW1** — Cisco 2960-24TT central switch connecting the router, server, and both access points.
- **AP1** — Main-house wireless access point advertising `LabWiFi`.
- **AP2** — Remote-area wireless access point representing garage coverage and advertising `LabWiFi-Guest`.
- **Server0** — Wired server configured with a static address.
- **Laptop0, Smartphone0, and PC0** — Wireless clients connecting through the access points.

Both access points use WPA2-PSK with AES encryption. Although they advertise different SSIDs, they belong to the same `192.168.50.0/24` LAN.

## Network Topology

![Wireless LAN topology](Screenshots/topology-overview.png)

The wired connections shown in the topology are:

- R1 `GigabitEthernet0/0` to SW1 `GigabitEthernet0/1`.
- Server0 to SW1 `FastEthernet0/1`.
- AP1 Port 0 to SW1 `FastEthernet0/2`.
- AP2 Port 0 to SW1 `FastEthernet0/3`.

Laptop0 and Smartphone0 connect wirelessly to AP1, representing wireless clients inside the main house. PC0 connects wirelessly to AP2, representing a client in a remote area such as a garage.

AP1 and AP2 are connected to SW1 through separate Ethernet connections. In a real deployment, AP2 can be installed in a physically distant area and connected back to the central switch through a suitable Ethernet cable. This provides wired backhaul for the remote access point while keeping both access points within the same LAN.

The physical separation is a conceptual deployment scenario represented by the Packet Tracer topology.

## Wireless Network Configuration

| Access Point | SSID | 2.4 GHz Channel | Authentication | Encryption |
|---|---|---:|---|---|
| AP1 | `LabWiFi` | 6 | WPA2-PSK | AES |
| AP2 | `LabWiFi-Guest` | 11 | WPA2-PSK | AES |

Both access points use WPA2-Personal with a pre-shared key and AES encryption. The configuration screenshot records the lab demonstration passphrases. These are lab-only values and must never be reused as real wireless passwords.

![Access point security configuration](Screenshots/access-point-security.png)

**Wireless coverage and network design:** AP1 and AP2 advertise different SSIDs (`LabWiFi` and `LabWiFi-Guest`) to identify their respective wireless coverage areas. AP1 represents the main house, while AP2 represents a remote area such as a garage.

Both access points connect to the same central switch and bridge wireless clients into the same `192.168.50.0/24` LAN. The different SSIDs do not create separate routed networks or security isolation. No separate guest VLAN, guest ACL, or client-isolation policy is configured.

The purpose of the second access point is to extend wireless coverage through a wired Ethernet connection, not to create an isolated guest network.

The final captured AP settings show AP1 on channel 6 and AP2 on channel 11. The documentation follows the values in the final configuration screenshot.

## IP Addressing Plan

The network uses `192.168.50.0/24` with R1 as the default gateway. R1 provides DHCP to wireless clients. Addresses from `192.168.50.1` through `192.168.50.20` are excluded from dynamic allocation, preserving the range for infrastructure and static assignments.

| Device | IPv4 Address | Subnet Mask | Default Gateway | Assignment |
|---|---|---|---|---|
| R1 `GigabitEthernet0/0` | `192.168.50.1` | `255.255.255.0` | — | Static router interface |
| Server0 | `192.168.50.10` | `255.255.255.0` | `192.168.50.1` | Static, per lab plan |
| Laptop0 | `192.168.50.21` | `255.255.255.0` | `192.168.50.1` | DHCP lease |
| Smartphone0 | `192.168.50.22` | `255.255.255.0` | `192.168.50.1` | DHCP lease |
| PC0 | `192.168.50.24` | `255.255.255.0` | `192.168.50.1` | DHCP lease |

The three client addresses are visible in the supplied `ipconfig` and DHCP-binding screenshots.

![Wireless client IP configuration](Screenshots/wireless-client-addresses.png)

## Network Features

- Two wireless access points with independently named SSIDs.
- WPA2-PSK authentication with AES encryption on both APs.
- Separate 2.4 GHz channel assignments for the two APs.
- Cisco 2911 router providing the `192.168.50.1/24` default gateway.
- DHCP pool named `WLAN` for wireless client addressing.
- Excluded address range for the router and static-address space.
- Static IPv4 configuration for the wired server, as specified in the lab plan.
- Wireless connectivity for a laptop, smartphone, and PC.
- Verification using `ipconfig`, `show ip dhcp pool`, `show ip dhcp binding`, and `show ip interface brief`.

## Configuration Summary

### R1 — Router and DHCP

- `GigabitEthernet0/0` is configured as `192.168.50.1/24` and is shown as up/up in the captured interface output.
- DHCP pool `WLAN` serves the `192.168.50.0/24` subnet.
- The default gateway supplied to clients is `192.168.50.1`.
- `192.168.50.1` through `192.168.50.20` are excluded from DHCP allocation.

### AP1 and AP2

- AP1 represents the main-house wireless access point.
- AP2 represents a remote wireless access point, such as one installed in a garage.
- AP1 advertises `LabWiFi` on channel 6 using WPA2-PSK/AES.
- AP2 advertises `LabWiFi-Guest` on channel 11 using WPA2-PSK/AES.
- Both access points connect directly to SW1 through Ethernet.
- Both APs bridge wireless clients into the same `192.168.50.0/24` LAN.
- R1 remains the single default gateway and DHCP server for both wireless coverage areas.

The separate SSIDs identify the access points' wireless networks but do not provide network isolation.

### Wireless Clients

- Laptop0 and Smartphone0 use AP1 (`LabWiFi`).
- PC0 uses AP2 (`LabWiFi-Guest`).
- The captured client settings show DHCP addresses `192.168.50.21`, `.22`, and `.24`, all using `192.168.50.1` as the gateway.

## DHCP Verification

The router CLI screenshot shows:

- DHCP pool `WLAN` for `192.168.50.0/24`.
- Three leased addresses.
- One excluded-address entry/range.
- `GigabitEthernet0/0` with address `192.168.50.1` and status up/up.
- DHCP bindings for `192.168.50.21`, `192.168.50.22`, and `192.168.50.24`.

![DHCP pool, router interface, and client bindings](Screenshots/dhcp-pool-and-bindings.png)

## Troubleshooting Exercises

The lab procedure includes controlled failure scenarios to understand wireless association and IP addressing:

1. Use an incorrect PSK to confirm that a client cannot join the secured SSID.
2. Configure a client with TKIP while the AP uses AES, then restore the matching AES setting.
3. Exclude the entire DHCP pool to reproduce an APIPA address, then remove the incorrect exclusion and restore the intended `.1`–`.20` exclusion range.
4. Disconnect an access point from SW1 to observe that wireless association alone does not provide access to the wired LAN or server.

These exercises are part of the lab workflow; the supplied screenshots document the restored final configuration and successful DHCP lease state.

## Connectivity Verification

The lab's client-side checks are:

```text
ipconfig /all
ping 192.168.50.1
ping 192.168.50.10
```

The smartphone can also use its web browser to access `http://192.168.50.10` when the server's HTTP service is enabled. On R1, use:

```text
show ip dhcp pool
show ip interface brief
show ip dhcp binding
```

The screenshots in this repository directly verify the wireless security settings, client IPv4 settings, router interface state, DHCP pool, and DHCP bindings. A separate ping-output or browser-page screenshot was not included in the supplied evidence set, so those application/connectivity checks are documented as lab verification steps rather than presented as screenshot-proven results.

## Project Files

| File | Description |
|---|---|
| [`Packet-Tracer/Wireless_Lab_SSID_WPA2_Access_Point.pkt`](Packet-Tracer/Wireless_Lab_SSID_WPA2_Access_Point.pkt) | Editable Cisco Packet Tracer simulation; add the `.pkt` file here. |
| [`Screenshots/topology-overview.png`](Screenshots/topology-overview.png) | Complete wireless network topology. |
| [`Screenshots/access-point-security.png`](Screenshots/access-point-security.png) | AP1 and AP2 SSID, channel, WPA2-PSK, and AES settings. |
| [`Screenshots/wireless-client-addresses.png`](Screenshots/wireless-client-addresses.png) | DHCP addressing on Laptop0, Smartphone0, and PC0. |
| [`Screenshots/dhcp-pool-and-bindings.png`](Screenshots/dhcp-pool-and-bindings.png) | Router DHCP pool, interface status, and client bindings. |
| [`Documentation/configuration-notes.md`](Documentation/configuration-notes.md) | Router, DHCP, access point, and client configuration summary. |
| [`Documentation/ip-addressing-table.md`](Documentation/ip-addressing-table.md) | IP addressing and DHCP lease inventory. |
| [`Documentation/ping-test-results.md`](Documentation/ping-test-results.md) | Connectivity test procedure and evidence status. |

## Repository Structure

```text
wireless-ssid-wpa2-access-point-lab/
│
├── README.md
│
├── Packet-Tracer/
│   └── Wireless_Lab_SSID_WPA2_Access_Point.pkt
│
├── Screenshots/
│   ├── topology-overview.png
│   ├── access-point-security.png
│   ├── wireless-client-addresses.png
│   └── dhcp-pool-and-bindings.png
│
└── Documentation/
    ├── configuration-notes.md
    ├── ip-addressing-table.md
    └── ping-test-results.md
```

## Scope and Notes

## Scope and Notes

This is a simulated wireless networking lab created in Cisco Packet Tracer.

The project demonstrates a dual-access-point deployment in which AP1 provides wireless coverage for a main house and AP2 provides wireless coverage for a physically distant area, such as a garage.

Both access points connect to the central switch through Ethernet backhaul and share the same LAN, DHCP service, and default gateway.

The implementation covers WPA2-PSK/AES wireless security, multiple SSIDs, 2.4 GHz channel selection, DHCP address assignment, and wireless client connectivity.

The garage deployment represents a conceptual physical installation. Actual cable distance, wireless coverage, signal strength, and interference were not measured in this simulation.

The SSID passphrases shown in the screenshots are demonstration values only and are not intended for production use.
