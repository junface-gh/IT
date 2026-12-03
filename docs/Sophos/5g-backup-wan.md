# 5G Backup WAN

This page describes how the **5G backup WAN** was added to the main office Sophos Firewall HA cluster, how the backup link was brought up after it refused to pass traffic, and how failover was tested.

Menu paths follow the Sophos Firewall web admin console (SFOS 21.5) and the Inseego FX4100 web UI.

---

## 1. Design

| Decision | Choice | Reason |
|---|---|---|
| Backup medium | 5G cellular | Shares no cable, conduit or ISP core with the primary fiber line |
| Carrier | A different carrier from the primary ISP, chosen on 5G coverage at the site | An outage at one provider does not affect the other |
| Plan | Business plan with a **static public IPv4** | A fixed IP keeps inbound services and IP allow lists predictable during failover |
| Gateway | Inseego FX4100 in **IP Passthrough (IPPT)** mode | The firewall gets the public IP directly, so NAT and firewall rules stay on the Sophos, with no double NAT |
| Firewall role | Primary gateway = Active, 5G gateway = Backup | Cellular is used only during an outage, which keeps data use low |
| HA | The 5G gateway connects to Port4 of **both** HA nodes through an unmanaged switch | The backup WAN works whichever node is active |

---

## 2. Sizing and Line Selection

The backup line was sized from real usage instead of the primary line's contract speed.

1. Pulled one month of WAN traffic history from the firewall's reports
2. Result: **about 12 Mbps on average and about 45 Mbps at peak**
3. Sized the backup for the users who work on site
4. Requirements sent to the carrier:
    - Static public IPv4
    - IP Passthrough / bridge mode support on the gateway
    - A plan meant for backup use

---

## 3. 5G Gateway Configuration

Settings on the Inseego FX4100.

| Setting | Value |
|---|---|
| APN | The carrier's static IP APN |
| IP Passthrough (LAN settings) | **Enabled**, interface = the Ethernet port cabled to the firewall |
| Passthrough MAC | Set manually to the **HA virtual MAC of Port4** instead of "select automatically" |
| LAN IP of the gateway | A private subnet **used nowhere else on the network** (see section 5) |
| WAN ping | Enabled |

**Notes**

- IP Passthrough hands the cellular public IP to the first device found on the selected interface, and turns off the gateway's own Wi-Fi and routing features. The FX4100 user guide also states that IPPT cannot be set while an Ethernet WAN is active.
- On the FX4100, the port labelled **LAN** on the case is shown as a different "Ethernet" number in the web UI than the port labelled WAN. The cable to the firewall goes into the port that the IPPT setting points to.
- With HA, the active node answers with a **virtual MAC**, not the physical MAC of its own port. Pinning the passthrough MAC to the virtual MAC keeps the gateway pointed at whichever node is active after an HA switchover. The physical and virtual MACs can be compared on the node's advanced shell (for example with `ethtool -P Port4` for the physical one).
- The public IP, subnet mask and gateway were taken from the gateway's own **Internet Status** page. The generic subnet and gateway first given by the carrier did not match the line and were not used.

---

## 4. Sophos Firewall Configuration

### 4.1 Port4 interface

**Network > Interfaces > Port4**

| Setting | Value |
|---|---|
| Network zone | WAN |
| IPv4 configuration | **Static** |
| IPv4 / netmask | The static public IP and mask from the gateway's Internet Status page |
| Gateway name | A name for the 5G gateway |
| Gateway IP | The gateway IP from the same page |

DHCP on Port4 was tried first and conflicted with how the gateway hands over the address in IPPT mode. A static configuration is stable.

### 4.2 Device access

**Administration > Device access**: **Ping/Ping6** enabled for the WAN zone, so that gateway health probes and manual tests can complete over the WAN links.

### 4.3 WAN link manager

**Network > WAN link manager**

| Gateway | Type | Notes |
|---|---|---|
| Primary ISP (Port2) | **Active** | Carries all traffic in normal operation |
| 5G gateway (Port4) | **Backup** | Takes over only when the active gateway fails |

**Failover rule for each gateway**

- Probe: **PING to `8.8.8.8` OR `1.1.1.1`**
- The default probe is a ping to the gateway IP. The carrier's gateway address does not answer ICMP, which made the gateway look down even when the line was fine. Probing two public DNS resolvers through each link checks what actually matters, which is reaching the internet, and the OR condition keeps one resolver's hiccup from causing a false failover.

**Failover and failback behavior**

- When the probes through the primary gateway fail, the backup gateway is activated and traffic moves to Port4.
- When the primary gateway passes its probes again, traffic moves back automatically.

### 4.4 Firmware

Both HA nodes were upgraded to **SFOS 21.5 MR-2** as part of this work, so the cluster runs a current maintenance release.

---

## 5. Troubleshooting the Backup Link

### 5.1 Symptom

- Port4 had link, and the 5G gateway showed a good 5G connection with IPPT on and strong signal.
- In WAN link manager, the 5G gateway stayed **red**. No reply traffic ever came back through Port4.

### 5.2 What was ruled out

| Check | Result |
|---|---|
| Firmware upgrade on both HA nodes | No change |
| Cabling: direct to Node 1, direct to Node 2, through the switch | No change |
| Passthrough MAC: physical MAC vs. HA virtual MAC | Kept the virtual MAC (correct for HA), no change on its own |
| Health check target: gateway IP vs. public resolvers | Kept public resolvers (section 4.3), no change on its own |
| Same gateway model and same carrier plan at another site with a different firewall | **Worked**, which ruled out the carrier, the plan and the gateway hardware |

**A testing trap that was caught along the way:** a ping to `8.8.8.8` from the firewall looked successful, but it had left through the **primary** line. Every backup link test was done again with the source interface forced to **Port4** (ping with Port4 selected as the source interface).

### 5.3 Root cause: duplicate IP used as the ARP source

A packet capture on Port4 showed the answer:

```text
ARP, Request who-has <Port4 public IP> tell <LAN IP shared with Port1>   → no reply
```

- In IPPT mode the 5G gateway still needs the firewall's MAC, so it sends ARP requests for the public IP, **using its own LAN IP as the sender address**.
- The gateway's factory LAN IP was the **same address as the firewall's Port1 (LAN) IP**.
- The firewall saw an ARP packet arrive on a WAN port claiming to come from its own LAN address. It treated the packet as an IP conflict / spoof and **dropped it without replying**. Turning off IP spoof prevention did not change this.
- With no ARP reply, the gateway never learned where to send return traffic, so nothing came back on Port4.

### 5.4 Fix

1. Tried to set the gateway's LAN IP inside the cellular subnet. The firmware rejected it as invalid, since that range is reserved for passthrough.
2. Changed the gateway's LAN IP to a **private subnet that is not used anywhere else** on the network.
3. A new capture right after the change:

```text
ARP, Request who-has <Port4 public IP> tell <new unused LAN IP>
ARP, Reply <Port4 public IP> is-at <Port4 HA virtual MAC>
ICMP echo request / echo reply through Port4
```

The firewall answered ARP, ICMP round trips worked, and the 5G gateway turned **green** in WAN link manager.

### 5.5 Lesson applied

Before connecting any cellular or ISP gateway in passthrough or bridge mode, **change its default LAN IP to a subnet that does not overlap the firewall's networks**. Many gateways and firewalls ship with the same common default LAN address, so this conflict is easy to hit and hard to see, because the link itself looks healthy.

---

## 6. Failover and Failback Test

| Step | Action | Expected result | Result |
|---|---|---|---|
| 1 | Ping `8.8.8.8` with interface = Port4, on the directly connected node | Replies | Pass |
| 2 | Check WAN link manager | Both gateways green | Pass |
| 3 | Move to the production cabling (gateway → switch → Port4 on both nodes) and repeat steps 1–2 | Same | Pass |
| 4 | **Unplug the primary ISP line** | Backup gateway activates, office internet keeps working | Pass |
| 5 | Reconnect the primary ISP line | Traffic returns to the primary gateway automatically | Pass |

**After the test**

- A ping to the carrier's gateway IP still does not answer, while a ping to `8.8.8.8` on Port4 does. This is normal behavior for that gateway and is the reason the health checks target public resolvers.
- The configuration, topology and test steps were written into an internal SOP, so the test can be repeated after firmware upgrades or hardware changes.

---

## References

- [IP Passthrough (Inseego FX4100 User Guide)](https://inseego.com/resources/product-documentation/wavemaker-fx4100/user-guide/configuration/managing-your-network/lan-tab/ip-passthrough/)
- [Operation: Update Gateway (Sophos Firewall 21.5 API documentation)](https://docs.sophos.com/nsg/sophos-firewall/21.5/api/CONFIGURE/Network/Gateway/operations/updategateway.html)
