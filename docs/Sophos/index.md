# Sophos Firewall: ISP Failover

This project removes the **single internet line** as a single point of failure at the main office. The main office firewall, a Sophos XGS cluster, now fails over to a **5G cellular backup WAN** on its own when the primary fiber line goes down, and fails back when the line returns. A related fix standardized how the **Sophos Connect** VPN client is reinstalled on Windows PCs.

| Item | Details |
|---|---|
| Goal | Keep the main office online during an ISP outage, with automatic failover and failback and no manual steps |
| Technology | Sophos Firewall XGS 3100 (HA Active-Passive, SFOS 21.5), WAN link manager, Inseego FX4100 5G gateway in IP Passthrough mode, business static IP cellular plan, Sophos Connect, Windows `pnputil` |
| Scope | Backup WAN design and configuration, gateway health checks, root cause analysis of a backup link that would not come up, failover and failback test, a standard reinstall procedure for the VPN client |

---

## 1. Why a Single ISP Line Is a Risk

A site that has one ISP line has one path to everything outside the building. When that line goes down, the effect is wider than "no web browsing":

| What stops | Why |
|---|---|
| Cloud apps and email | Every SaaS session leaves through the same line |
| Remote access VPN | The VPN terminates on the same firewall, so remote users lose the office too |
| Business systems reached through the office | Anything that is only reachable through the office network becomes unreachable from everywhere |
| Phones and payments that use the internet | VoIP and card terminals share the same uplink |

An ISP outage is outside the company's control. The cause can be a fiber cut, a power problem, or a configuration error inside the ISP. The only defense on the customer side is a **second path that does not share the same failure**.

This project started after the main office lost its primary ISP. Office internet and remote VPN access went down together, because both depended on that one line.

---

## 2. Real-World Outage Cases

### Case 1. Rogers nationwide outage, Canada (8 July 2022)

- During a planned upgrade of its IP core network, Rogers staff removed a routing filter from distribution router configuration. The core routers were flooded with routing data and crashed. They had no overload protection.
- According to the CRTC's independent assessment, **more than 12 million customers** lost wireless and wireline service. That covered mobile, home internet, **business and institutional lines**, 9-1-1 calling, and the **Interac** payment network. Service came back gradually over roughly the next day.
- Among its recommendations, the assessment said Rogers should give its operations centre and critical remote sites **backup connectivity from third-party operators**.

### Case 2. Optus nationwide outage, Australia (8 November 2023)

- Optus internet, mobile and fixed-line services went down nationwide from 4:05 am, and the outage was declared over at about 4:00 pm.
- Per the Australian Senate committee report, about **10.2 million** subscribers and an estimated **400,000 small businesses** were affected. Hospitals, banks, payment terminals, train services and government agencies reported disruption. Optus said about half of the payment terminals on its network **could not switch to another provider**.
- Optus attributed the outage to changed routing information received from a peering network during a software upgrade. Around 90 routers shut themselves down to protect themselves.

### Design criteria taken from these cases

| What the cases show | How this project responds |
|---|---|
| A large ISP can lose its whole network from one internal error | The backup uses a **different carrier and a different medium** (cellular instead of fiber) |
| Businesses that could not switch providers stopped working | The firewall switches to the backup **automatically**, without staff on site |
| The CRTC recommended third-party backup connectivity for critical sites | The backup line is a dedicated business plan with a **static public IP**, used only for failover |
| "Link up" does not mean "internet works" | Health checks probe **public hosts through each link**, not just link state |

---

## 3. What Was Built

### 3.1 Components

| Component | Role | Details |
|---|---|---|
| 5G backup WAN | Second uplink on a different carrier, handed to the firewall in IP Passthrough mode | [5G Backup WAN](5g-backup-wan.md) |
| WAN link manager failover | Active/backup gateways with health-check based failover and failback | [5G Backup WAN](5g-backup-wan.md#4-sophos-firewall-configuration) |
| Root cause fix | Found and removed an ARP conflict that kept the backup link from ever passing traffic | [5G Backup WAN](5g-backup-wan.md#5-troubleshooting-the-backup-link) |
| Sophos Connect reinstall procedure | Standard cleanup and reinstall for PCs where the VPN client's TAP adapter would not install | [Sophos Connect](sophos-connect.md) |

### 3.2 Topology

```text
                      Internet
            ┌────────────┴────────────┐
     Primary ISP (fiber)        5G carrier (business static IP)
            │                         │
            │                  Inseego FX4100
            │                  (IP Passthrough)
            │                         │
            │                  Unmanaged switch
            │                    │         │
         Port2 ──────────┐   Port4      Port4
                    ┌────┴─────┴──┐   ┌──┴─────────┐
                    │ XGS Node 1  │═══│ XGS Node 2 │   HA Active-Passive
                    └──────┬──────┘   └──────┬─────┘
                         Port1 (LAN)       Port1 (LAN)
                           └────── Office LAN ──────┘
```

The backup gateway feeds **both** HA nodes through a small switch, so the backup WAN stays available whichever node is active.

### 3.3 Status

| Item | Status |
|---|---|
| 5G backup WAN on the main office HA cluster | In operation |
| Automatic failover and failback (health-check based) | In operation, verified by pulling the primary line |
| Sophos Connect reinstall procedure | Standard procedure, applied to affected PCs |

### 3.4 Build order

1. Size the backup line from real firewall traffic data and order a business static IP cellular plan → [5G Backup WAN](5g-backup-wan.md#2-sizing-and-line-selection)
2. Put the 5G gateway in IP Passthrough mode and give it a non-overlapping LAN subnet → [5G Backup WAN](5g-backup-wan.md#3-5g-gateway-configuration)
3. Configure Port4 and the backup gateway in WAN link manager → [5G Backup WAN](5g-backup-wan.md#4-sophos-firewall-configuration)
4. Verify the backup link on its own interface, then run a real failover test → [5G Backup WAN](5g-backup-wan.md#6-failover-and-failback-test)

---

## References

- [Assessment of Rogers Networks for Resiliency and Reliability Following the 8 July 2022 Outage, Executive Summary (CRTC)](https://crtc.gc.ca/eng/publications/reports/xona2024.htm)
- [Chapter 2: The Optus network outage (Parliament of Australia, Senate Environment and Communications References Committee)](https://www.aph.gov.au/Parliamentary_Business/Committees/Senate/Environment_and_Communications/OptusNetworkOutage/Report/Chapter_2_-_The_Optus_network_outage)
