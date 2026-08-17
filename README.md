# Containerized-DNS-Security-Ad-Blocking-Laboratory
This project details the design, deployment, and operational validation of a containerized **Pi-hole** DNS sinkhole operating within a Windows 11 host environment using **Docker Desktop** and the **WSL2 (Windows Subsystem for Linux)** backend.
## Executive Summary
This project details the design, deployment, and operational validation of a containerized **Pi-hole** DNS sinkhole operating within a Windows 11 host environment using **Docker Desktop** and the **WSL2 (Windows Subsystem for Linux)** backend. 

In modern network environments, unencrypted outbound DNS queries expose systems to tracking, device profiling, and malicious domain resolution. By deploying Pi-hole as a network-level DNS sinkhole, unwanted requests are intercepted at the domain resolution stage before any HTTP/HTTPS connections are established. This lab serves as a standalone security module and establishes an essential network-hardening layer that will eventually integrate into a multi-tiered homelab architecture alongside OPNsense and Wazuh.

---

## Key Architecture & Specifications

### System Environment
* **Host Machine:** Generic Workstation Host
* **Operating System:** Windows 11 Home / Pro (Build 22H2)
* **Virtualization Engine:** Docker Desktop v4.x with WSL2 Integration
* **Container Base Image:** `pihole/pihole:latest`

### Network & Service Configuration
* **Web Management Console Port:** `8080` (`http://localhost:8080/admin`)
* **DNS Service Ports:** `53/TCP` and `53/UDP`
* **Upstream DNS Providers:** Quad9 (Filtered, DNSSEC, ECS) & Google Public DNS (8.8.8.8)
* **Primary Blocklist:** StevenBlack Unified Adlist (98,950 domains loaded)

---

## Operational Data Flow

```
[ Local Client / Applications ]
               │
               ▼ (Standard Unencrypted Port 53 DNS Request)
[ Windows Physical Network Adapter (Wi-Fi IPv4) ]
               │
               ▼
[ Docker Port Forwarding (Port 53 TCP/UDP) ]
               │
               ▼
[ Containerized Pi-hole Engine ]
         ├──► Domain in Blocklist? ──► YES ──► Return 0.0.0.0 (Sinkholed)
         └──► Domain Safe?        ──► NO  ──► Forward to Upstream Resolvers (Quad9 / Google)
                                                        │
                                                        ▼
                                          [ External Internet Resolution ]
```

---

## Detailed Deployment & Configuration Steps

### Step 1: Container Orchestration & Instantiation
The container was provisioned using the Docker CLI interface. Environmental variables were defined to establish local time zone alignment, administrative interface access, and persistent volume mounts for gravity databases and configuration persistence across container restarts.

```powershell
docker run -d `
  --name pihole `
  -p 53:53/tcp `
  -p 53:53/udp `
  -p 8080:80/tcp `
  -e TZ=America/New_York `
  -e WEBPASSWORD=REDACTED_ADMIN_PASSWORD `
  --restart=unless-stopped `
  pihole/pihole:latest
```

### Step 2: Interactive Terminal Password Recovery
During post-deployment testing, authentication sync required a manual credentials reset. Instead of redeploying the container instance, administrative control was re-established directly within the running container via Docker Desktop's interactive `Exec` CLI console:

```bash
# Execute within container shell context
pihole setpassword
```

### Step 3: Host Network Adapter Configuration
To route local network traffic through the containerized sinkhole, host network settings were manually modified:

1. **Adapter Selection:** Identified the active physical network adapter via `ipconfig` (**Wireless LAN Adapter Wi-Fi**). Virtual interfaces such as `vEthernet (WSL)` and `vEthernet (Default Switch)` were intentionally bypassed as they are internal Windows Hyper-V bridges inaccessible to external network hardware.
2. **DNS Server Override:** Changed Windows DNS assignment from **Automatic (DHCP)** to **Manual**, setting the **Preferred DNS** to the Wi-Fi adapter's local IPv4 address.
3. **Encrypted DNS Fallback Management:** Resolved the *"Invalid DNS over HTTPS template"* Windows 11 error by setting the **DNS over HTTPS encryption** policy to **Unencrypted only**. This disabled forced DoH template validation and allowed local port 53 traffic interception.

---

## Verification & Metrics

System validation was verified by executing active host web browsing sessions and inspecting real-time query interception via the Pi-hole Web Admin Console.

### Operational Metrics Captured
* **Total Queries Processed:** 20
* **Blocked Queries Intercepted:** 4
* **Block Efficiency Ratio:** 20.0%
* **Active Network Clients:** 2 (Host loopback interface + physical Wi-Fi network interface)

![Pi-hole Administrative Dashboard Metrics](./images/pihole-dashboard-metrics.png)
*Figure 1: Pi-hole administrative dashboard displaying system health metrics, query log activity, and percentage block ratios.*

---

## Comprehensive Defense-in-Depth Analysis

A crucial concept demonstrated in this project is the complementary relationship between network-level DNS filtering and client-side browser content blocking.

| Security Layer | Tool | Operation Mechanism | Advantages | Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **Network / DNS Layer** | **Pi-hole** | Intercepts domain resolution at port 53 before connections open. | Covers all system applications, OS background telemetry, smart devices, and non-browser applications. Lightweight and centralized. | Cannot block cosmetic ad frames, inline video ads hosted on parent media domains (e.g., YouTube), or DOM script elements. |
| **Browser / Application Layer** | **uBlock Origin** | Inspects and manipulates rendered HTML/JS inside web browsers. | Performs cosmetic DOM element hiding, blocks inline video advertisements, and filters dynamic JavaScript execution. | Limited to web browsers with extension support; cannot inspect system background services, desktop software, or IoT devices. |

**Strategic Conclusion:** Neither tool completely replaces the other. Operating Pi-hole alongside uBlock Origin implements a true **defense-in-depth architecture**, where Pi-hole minimizes overall network telemetry and domain lookups, while uBlock Origin cleans up cosmetic page layouts and dynamic web scripts.

---

## Future Laboratory Roadmap

1. **OPNsense Subnet Integration:** Transition Pi-hole from a single-host testing setup to the primary recursive DNS resolver for isolated virtual lab subnets (G15 / testing segments) managed by an OPNsense firewall.
2. **Wazuh SIEM Ingestion:** Configure syslog forwarding to stream Pi-hole query logs (`/var/log/pihole/pihole.log`) directly into a central **Wazuh** security intelligence environment for automated threat correlation and DNS anomaly alerting.
3. **Custom Local DNS Records:** Configure internal domain overrides within Pi-hole to allow human-readable domain access to localized lab services and web utilities.
