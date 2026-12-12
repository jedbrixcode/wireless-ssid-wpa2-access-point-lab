# Configuration Notes

## Router R1

- Device: Cisco 2911.
- LAN interface: `GigabitEthernet0/0`.
- Gateway address: `192.168.50.1/24`.
- Interface status shown in the CLI evidence: up/up.
- DHCP pool name: `WLAN`.
- DHCP network: `192.168.50.0/24`.
- DHCP default router: `192.168.50.1`.
- Excluded range: `192.168.50.1`–`192.168.50.20`.

Relevant router configuration from the lab procedure:

```text
enable
configure terminal
hostname R1
interface g0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 192.168.50.1 192.168.50.20
ip dhcp pool WLAN
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
end
copy running-config startup-config
```

## Switch SW1 and Wired Connections

- Device: Cisco 2960-24TT.
- R1 `GigabitEthernet0/0` connects to SW1 `GigabitEthernet0/1`.
- Server0 connects to SW1 `FastEthernet0/1`.
- AP1 Port 0 connects to SW1 `FastEthernet0/2`.
- AP2 Port 0 connects to SW1 `FastEthernet0/3`.

### Physical Deployment Concept

The two access points represent wireless coverage in separate physical areas:

- **AP1 — Main House:** Provides wireless connectivity for devices inside the primary building.
- **AP2 — Remote Garage:** Provides wireless connectivity in a physically separated area, such as a garage.

AP2 connects to SW1 through an Ethernet cable, representing a wired backhaul connection from the main network to the remote area.

Both access points remain connected to the same switch and LAN. No second router or separate subnet is required for this design.

## Access Point Settings

| Setting | AP1 | AP2 |
|---|---|---|
| Deployment Area | Main House | Remote Garage |
| SSID | `LabWiFi` | `LabWiFi-Guest` |
| Wireless Band | 2.4 GHz | 2.4 GHz |
| Channel | 6 | 11 |
| Authentication | WPA2-PSK | WPA2-PSK |
| Encryption | AES | AES |

Both access points provide wireless coverage in different physical areas while connecting to the same wired LAN.

AP1 serves the main-house area, while AP2 extends coverage to the remote garage through an Ethernet connection to SW1.

The SSIDs are different for wireless network identification. They do not represent separate routed networks or isolated guest access.

The PSKs are demonstration values visible in the Packet Tracer screenshot. Do not reuse them as real network credentials.

## Wireless Clients

- Laptop0 connects to AP1 using `LabWiFi`.
- Smartphone0 connects to AP1 using `LabWiFi`.
- PC0 connects to AP2 using `LabWiFi-Guest`.
- Laptop0 uses the `PT-LAPTOP-NM-1W` wireless module according to the lab procedure.
- All three clients obtain IPv4 settings through DHCP.

## Server0

- Static IPv4 address specified by the lab: `192.168.50.10/24`.
- Default gateway: `192.168.50.1`.
- The server is wired to SW1 `FastEthernet0/1`.
- The lab uses `http://192.168.50.10` as the browser connectivity target when HTTP is enabled.

The supplied screenshots do not include Server0's IP Configuration or Services window; the static address and HTTP role above follow the lab configuration instructions.

## Configuration and Verification Commands

```text
show ip dhcp pool
show ip interface brief
show ip dhcp binding
```

The captured DHCP output shows three active leases and bindings for `.21`, `.22`, and `.24`. The router's `GigabitEthernet0/0` is shown as `192.168.50.1` and up/up.

## Network Scope

This lab demonstrates a dual-access-point wireless LAN design using Ethernet backhaul.

AP1 represents the main-house wireless access point, while AP2 represents a remotely installed access point, such as one located in a garage. Both access points connect to the same central Cisco 2960 switch.

The Cisco 2911 router provides a single default gateway and DHCP service for the entire `192.168.50.0/24` network.

The two SSIDs are independently named but share the same LAN. This implementation does not include separate VLANs, guest ACLs, or wireless client isolation.

The project demonstrates wireless coverage extension through additional wired access points rather than a second router or a separate routed network.
