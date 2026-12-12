# Wireless Coverage and Connectivity Test Results

## Evidence Summary

The supplied screenshots directly demonstrate the final wireless settings and DHCP addressing state.

| Check | Expected / Observed Value | Evidence Status |
|---|---|---|
| AP1 wireless security | `LabWiFi`, WPA2-PSK, AES, channel 6 | Verified in AP settings screenshot |
| AP2 wireless security | `LabWiFi-Guest`, WPA2-PSK, AES, channel 11 | Verified in AP settings screenshot |
| Laptop0 DHCP | `192.168.50.21/24`, gateway `192.168.50.1` | Verified in client screenshot and DHCP binding |
| Smartphone0 DHCP | `192.168.50.22/24`, gateway `192.168.50.1` | Verified in client screenshot and DHCP binding |
| PC0 DHCP | `192.168.50.24/24`, gateway `192.168.50.1` | Verified in client screenshot and DHCP binding |
| R1 LAN interface | `192.168.50.1`, up/up | Verified in router CLI screenshot |
| DHCP pool `WLAN` | Three leased addresses | Verified in router CLI screenshot |
| Server0 static IP | `192.168.50.10/24` | Specified in lab instructions; no server IP screenshot supplied |

## Client-Side Connectivity Checks

Run these commands from each wireless client using **Desktop > Command Prompt**:

```text
ipconfig /all
ping 192.168.50.1
ping 192.168.50.10
```

Expected checks:

- Each wireless client should have a `192.168.50.x/24` address from DHCP.
- Each client should use `192.168.50.1` as its default gateway.
- The gateway ping should confirm reachability to R1.
- The server ping should confirm routed LAN reachability to Server0.

On Smartphone0, open the web browser and visit `http://192.168.50.10` after confirming that Server0's HTTP service is enabled.

**Evidence limitation:** The screenshots supplied for this repository show client IP settings and router DHCP bindings, but do not include the ping command output or the server browser page. Those tests are listed as the lab's connectivity checks; this documentation does not claim a screenshot-verified ping or HTTP result.

## Router-Side Verification

Run on R1:

```text
show ip dhcp pool
show ip interface brief
show ip dhcp binding
```

The captured output shows:

- Pool `WLAN` for `192.168.50.0/24`.
- Three leased addresses.
- One excluded-address entry/range.
- `GigabitEthernet0/0` at `192.168.50.1`, status up/up.
- DHCP bindings for `192.168.50.21`, `192.168.50.22`, and `192.168.50.24`.

## Fault-Injection Exercises in the Lab Procedure

| Scenario | Expected Behavior | Recovery |
|---|---|---|
| Enter an incorrect WPA2 passphrase on a client | Client cannot join the secured SSID | Restore the matching AP PSK |
| Set the client to TKIP while the AP uses AES | Client cannot establish the expected secured connection | Set the client encryption to AES |
| Exclude `192.168.50.1` through `192.168.50.254` from DHCP | Clients may associate with Wi-Fi but fail to obtain a DHCP lease and may show an APIPA address | Remove the incorrect exclusion and restore the `.1`–`.20` exclusion |
| Disconnect AP1 from SW1 | Main-house wireless clients may remain associated with AP1 but lose access to the wired LAN | Reconnect AP1 to SW1 |
| Disconnect AP2 from SW1 | Remote-area wireless clients may remain associated with AP2 but lose access to the wired LAN | Reconnect AP2 to SW1 |

These exercises demonstrate the distinction between wireless association and access to the wired network. An access point provides wireless bridging, but it still requires its Ethernet connection to the central network.

The final DHCP screenshot shows the restored state with three active client leases. The supplied screenshot set does not contain a separate capture for each fault-injection scenario.
